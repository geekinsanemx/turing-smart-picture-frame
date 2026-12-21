# Changelog

## v1.2.0 (2026-12-20)

### Added

- **display**: add --daemon to keep running when the display is unplugged

### Fixed

- **display**: treat only serial errors as a lost display and time out every write

## 1.1.3 - 2026-11-14

- Faster display startup on the official Turing 3.5" (revision A, USB serial number USB35INCHIPSV2): the reset no longer waits a fixed 5 s, the port is opened again as soon as the display is back on the USB bus (detected again with --port AUTO, since it may change; up to 10 s from the reset in total, the rest of the 5 s if the display does not disconnect), and the HELLO command it never answers (1 s read timeout) is skipped. Other revision A displays keep the 5 s wait and HELLO. Ports given as a symlink (/dev/serial/by-id/...) are recognized. At startup a revision A port that is not available yet (e.g. the display is still restarting after the previous run) is waited for up to 10 s instead of exiting at once. Ctrl+C or SIGTERM stops these waits at once. On exit, revision A is reset (it shows its startup screen) and its port released instead of being filled with black; other revisions are still filled with black; nothing is sent when the port is not open. Without --auto-refresh, the full scan after a --preload-images start is tried again every DROPPED_RETRY if it fails or cannot be applied. With several --images directories, the next one is not scanned at startup once --preload-images images were found; the startup scan stops at the Nth image without looking for more

## 1.1.2 - 2026-11-14

- --preload-images N means a fast start: the scan stops at the first N images found, they are classified and shown in random order (each one processed when its turn comes, as without --preload-images), while the full scan and classification run in a separate thread. When it ends, the rotation queues are rebuilt from all the images: the ones not shown yet in random order, the ones already shown at the end, each image once. The full scan runs also without --auto-refresh; with it, rescans follow every --auto-refresh. The preloaded batches of 1.1.0 (PRELOAD_DIR) are removed, and a preload/ directory left by them is deleted at startup. Without --preload-images every image is still scanned and classified before the first one is shown

## 1.1.1 - 2026-11-13

- The screen is cleared (filled with black) on exit: Ctrl+C, SIGTERM, SIGQUIT or a fatal error

## 1.1.0 - 2026-11-12

- --preload-images N now really preloads: a batch of N random images (all --images directories together) is processed, portraits already paired, and saved fitted to the screen in its own directory, PRELOAD_DIR ($XDG_CACHE_HOME/tspf/preload, outside the --cache-size limit); the slideshow shows the batch from there without reading the source files, so a share that goes away does not interrupt it. While a batch is shown, the next one is prepared a few images per change (the first batch, at startup, at once); when the current batch ends it replaces it and the old one is deleted; if none of the new batch's images can be read (e.g. the share is not available), the current batch is shown again. Backgrounds already in the cache are linked into the batch instead of encoded again. A portrait whose pair partner cannot be read is shown alone; a symlink at PRELOAD_DIR is replaced by a directory, so nothing is written or deleted outside the cache. --preload-images without a value means 100 (PRELOAD_IMAGES_DEFAULT), at most 1000 (MAX_PRELOAD_IMAGES); not given or 0 processes each image when its turn comes, as before. The previous random sampling (only N images classified, re-sampled after all were shown) is replaced by the batches. Without --preload-images, looking for a readable image stops after SELECTION_TIMEOUT (10 s) per change (the default background is shown and the search goes on at the next change), images that could not be read are tried again after DROPPED_RETRY (10 min) also without --auto-refresh, and "none of the images can be read" is logged once instead of every change. The version is logged as the first line at startup and shown in --help

## 1.0.14 - 2026-11-12

- --images can be repeated to show the images of several directories (--images A --images B); each one must exist and be readable. A directory given twice (same device/inode, e.g. through a symlink or a bind mount) is used once; with --recursive, a directory inside another --images directory is ignored (logged), since the recursive search already reads it; the same file under different paths (symlink, hardlink) counts once per path. --preload-images samples from all directories together. An empty --images path is rejected instead of meaning the current directory. During --auto-refresh each directory is checked against the device/inode recorded at startup: one that cannot be read or changed (e.g. an unmounted share) keeps its known images while the others are rescanned, as with a single directory before. An image that cannot be opened when its turn comes is skipped and the next ones are tried, through the whole rotation if needed (the limit of 5 attempts is removed; the search stops at shutdown); when the rotation queues run empty they are rebuilt from the discovered images, so images skipped while a share was unavailable come back also without --auto-refresh. With --recursive, nested --images directories are detected by real path (symlinks resolved) Default --interval (IMAGE_ROTATION_INTERVAL) changed from 30 to 60 seconds

## 1.0.13 - 2026-11-04

- Image changes aligned to the clock: the first image is shown at startup, every following change happens at a multiple of --interval counted from local midnight (30 -> :00 and :30, 1h -> X:00:00). --interval accepts seconds or a number with unit s/m/h/d (30, 5m, 1h, 1d) and only values that keep changes on round clock times: multiples of 5 s that divide an hour (5s ... 30m, 1h) or whole hours that divide a day (2h, 3h, 4h, 6h, 8h, 12h, 1d); multiples follow the local wall clock across daylight saving changes and are rescheduled after wall clock adjustments. The next image is prepared and loaded in memory before its change time (the main loop no longer reads the cache, so eviction cannot skip a change), and the main loop draws on whole seconds, so the change starts on time. --auto-refresh [DURATION] (seconds or s/m/h/d units like --interval, any value from 1 s; 1h when given without a value) rescans the source directory in its own thread: new images join the end of the rotation queue, deleted ones leave it, without interrupting the clock or the rotation. Orientation of each image is remembered per (path, mtime, size), so a rescan only opens new or modified files; an image whose orientation changes at the same path moves to the other queue, and portraits pair again as soon as two are available. A rescan where the images directory cannot be read is discarded and the current images are kept; unreadable subdirectories are skipped and their known images kept. Images that cannot be read are retried on every rescan. The fallback background is retained in memory rather than queued as an evictable cache-file source. The rotation state has a single owner, the rotation thread: the refresh thread only scans and classifies the images that can rotate (all of them, or the current --preload-images sample, read from the immutable image_list tuple) and hands over only the latest scan (a single slot swapped under a small lock); rescans, samples and selection are applied by the rotation thread, so the queues need no lock. Classifications are shared through the thread-safe OrientationCache. A failure while applying a rescan keeps the current images. When none of a new sample's images can be shown, the current queues are kept and shown again. An image that fails to process is classified again from the file and dropped if unreadable, and the next image is tried, so the change is not skipped. Cache writes are best effort. The date and day are redrawn when the date changes, also on the same background. A wake-up that is late by the same amount on the wall and elapsed clocks (load, suspend) changes the image at once instead of being taken for a wall clock jump. --auto-refresh accepts up to 365d --images must be an existing, readable directory: otherwise the program exits with an argument error instead of creating it (not checked with --font-list, which needs no images)

## 1.0.12 - 2026-11-01

- The effective configuration is logged at startup, before the display is initialized: every command line option with its value, including defaults, plus the cache directory and log file. The scattered startup lines for the cache, log file, rotation interval, source directory and recursive search were removed (now in that block)

## 1.0.11 - 2026-11-01

- log.log moved from the current working directory to $XDG_CACHE_HOME/tspf (default ~/.cache/tspf), SIMU screencap.png/tmp to its simu/ subdirectory: running from the images directory no longer writes files there. CACHE_DIR now comes from library.log.APP_DIR

## 1.0.10 - 2026-10-29

- Image scaling modes: --scale-mode {auto, fill, fit, blur} (default auto). auto crops at most --max-crop percent per side (default 15) and shows the rest whole over a blurred, darkened copy of the image; fill keeps the previous crop-to-fill. Portrait pairs and lone portraits use the same mode. --min-coverage PCT (default 40) skips images that would cover less than PCT of the screen (very wide panoramas). Scale settings are part of the cache key

## 1.0.9 - 2026-10-28

- Overlay text contrast: --text-contrast {auto+outline, auto, outline, box, off} (default auto+outline). auto picks, per background, the color with the best WCAG contrast between the dark-bg and light-bg colors of TIME_STYLE/DATE_STYLE/DAY_STYLE; outline adds a 2 px outline (OUTLINE_WIDTH) in the opposite color; box draws a translucent box (BOX_ALPHA)

## 1.0.8 - 2026-10-28

- --font accepts a bundled font name (folder in res/fonts, case-insensitive, e.g. pacifico) or a path to a custom .ttf/.otf; --font-list prints the bundled fonts and exits

## 1.0.7 - 2026-10-28

- Processed images moved from ./.images to a persistent cache in $XDG_CACHE_HOME/tspf (default ~/.cache/tspf): files named by SHA-256 of the source image content + processing parameters, so they are reused across runs and for identical images in different directories; --cache-size MB (default 100) deletes least recently used files when exceeded; background kept in memory as a single PIL image (no longer every displayed path in lcd_comm.image_cache, which grew without limit and could show stale content for reused names)

## 1.0.6 - 2026-10-28

- Renamed --max-images to --preload-images (MAX_IMAGES -> PRELOAD_IMAGES); image discovery matches extensions case-insensitively (.jpg, .JPG, .Jpg, ...) using os.walk, hidden files and directories are skipped as before

## 1.0.5 - 2026-10-28

- Command line options for the hardcoded settings: --interval, --revision, --port, --brightness, --time-size, --date-size, --day-size (defaults = previous values); --max-images N: only N random images of the discovered ones are opened/categorized, a new random sample is taken once every image of the current sample has been shown; a lone portrait image next to landscape images is now shown (as landscape) instead of never

## 1.0.4 - 2026-10-28

- Time/date/day overlay right-aligned to the screen edge and stacked from the bottom using the real glyph extents of the selected font (any --font fits; no clipping, no leftover pixels); overlay sizes/colors in TIME_STYLE, DATE_STYLE, DAY_STYLE

## 1.0.3 - 2026-10-28

- Bundled 10 SIL OFL fonts in res/fonts/ (from google/fonts) for use with --font

## 1.0.2 - 2026-10-28

- Renamed to turing_smart_picture_frame.py (module) + turing-smart-picture-frame.py (launcher); installed command is now 'turing-smart-picture-frame'; added --font option (default: bundled DejaVuSans-Bold.ttf); larger overlay text: time 34 (y = height - 35), date 22, day 24

## 1.0.1 - 2026-10-28

- Bundle DejaVuSans-Bold.ttf in res/fonts/dejavu and resolve FONT_PATH with importlib.resources (no longer depends on system fonts or on the current working directory); installable with pyproject.toml, provides the 'picture_frame' command

## 1.0.0 - 2026-10-28

- Initial version (turing-smart-screen-python branch picture-frame-and-demo)
