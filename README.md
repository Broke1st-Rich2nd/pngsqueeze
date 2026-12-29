# Squeeze screenshots into the smallest PNG

Lossless PNG re-encoder for 1280x720 RGBA screenshots (make.fun png-squeeze-01).

How it works: for each screenshot it screens every colour form (palette, grey,
grey+alpha, RGB, RGBA) times every filter choice with zlib level 9, refines the
best two with three zlib settings, and writes the smallest valid PNG. The PNG
codec is vendored from the kit's scorer/checker/png.mjs; the form and filter
logic from the kit's generator/subject/scale.mjs.

Deterministic: fixed choices and settings, first on a tie, no clock, no
randomness, no environment-dependent choice. Node 22, built-ins only, no
dependencies. Practice set score 705,347 (house baseline fixed-paeth: 420,399).
