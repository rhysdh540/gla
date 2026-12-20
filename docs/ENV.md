some of these might be helpful for debugging. unknown or malformed values are reported on stderr and ignored

| Variable          | Value                          | What it does                                                                                          |
|-------------------|--------------------------------|-------------------------------------------------------------------------------------------------------|
| `GLA_DEBUG`       | a folder                       | writes a log to `<folder>/log.txt`. Attach it to bug reports. without it gla logs nothing.            |
| `GLA_SAVE_FRAMES` | frame numbers, e.g. `600,1200` | requires `GLA_DEBUG`. saves the image shown at those frames as `<folder>/frame-N.ppm`.                |
| `GLA_LOG_PASSES`  | frame numbers                  | requores `GLA_DEBUG`. logs every render, compute and blit pass of those frames, with their GPU times. |
| `GLA_FEATURES`    | `name:on,name:off,...`         | turns the features below on or off                                                                    |

## Features

| Feature         | Default | What it does                                                                                                                                                                   |
|-----------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `force`         | depends | `force:off` disables gla, so everything goes straight to apple's normal driver. `force:on` forces gla to run even if it hasn't been verified to work on this macos version.    |
| `own`           | on      | `own:off` lets apple's compiler try compiling every shader first, and gla's compiles only the shaders apple can't.                                                             |
| `compat`        | unset   | controls the compatibility context. `compat:off` leaves old (pre-3.2) context requests on apple's OpenGL 2.1, and `compat:on` makes every context a 4.6 compatibility context. |
| `names`         | off     | `names:on` names each metal pass after its debug group/framebuffer/program, for xcode and instruments.                                                                         |
| `say:<version>` | 4.6     | reports a different OpenGL version. useful for testing mods against different gl versions, or for funny screenshots                                                            |
