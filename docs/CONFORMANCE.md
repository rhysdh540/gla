gla is tested with the Khronos OpenGL CTS (`KHR-GL46`) and piglit. results are from an M3 Pro on macOS 26.

## CTS

groups are sorted by the OpenGL version that made them core. "General" is groups that test across versions (GLSL constant expressions, pixel packing, limits, etc). "Skipped by the CTS" means the test skips it on every driver.

| OpenGL       |         Passing | Failing | Not supported | Skipped by the CTS |
|--------------|----------------:|--------:|--------------:|-------------------:|
| 3.0          |      100% (701) |  0% (0) |        0% (0) |             0% (0) |
| 3.1          |       100% (17) |  0% (0) |        0% (0) |             0% (0) |
| 3.2          |    99.33% (149) |  0% (0) |        0% (0) |          0.67% (1) |
| 3.3          |    72.45% (505) |  0% (0) |        0% (0) |       27.55% (192) |
| 4.0          |  97.54% (1,626) |  0% (0) |    2.34% (39) |          0.12% (2) |
| 4.1          |       100% (31) |  0% (0) |        0% (0) |             0% (0) |
| 4.2          |    99.54% (436) |  0% (0) |     0.46% (2) |             0% (0) |
| 4.3          |    94.94% (676) |  0% (0) |    5.06% (36) |             0% (0) |
| 4.4          |      100% (152) |  0% (0) |        0% (0) |             0% (0) |
| 4.5          |    94.48% (925) |  0% (0) |    3.88% (38) |         1.63% (16) |
| 4.6          |       100% (63) |  0% (0) |        0% (0) |             0% (0) |
| General      |  99.98% (9,965) |  0% (0) |     0.01% (1) |          0.01% (1) |
| **All core** | 97.89% (15,246) |  0% (0) |   0.74% (116) |        1.36% (212) |

unsupported cases need multisample images (metal has none), more than 4 samples, more vertex outputs than metal has, or a renderable `RGB9_E5` renderbuffer (not required by GL either).

## Extensions

`KHR-GL46` groups for extensions outside core 4.6:

| Extension                             |         Passing | Failing |  Not supported | Skipped by the CTS |
|---------------------------------------|----------------:|--------:|---------------:|-------------------:|
| `GL_ARB_sparse_texture`               |  99.27% (1,081) |  0% (0) |         0% (0) |          0.73% (8) |
| `GL_ARB_sparse_texture2`              |    79.90% (962) |  0% (0) |   20.10% (242) |             0% (0) |
| `GL_ARB_sparse_texture_clamp`         |      100% (575) |  0% (0) |         0% (0) |             0% (0) |
| `GL_ARB_sparse_buffer`                |       100% (82) |  0% (0) |         0% (0) |             0% (0) |
| `GL_KHR_blend_equation_advanced`      |       100% (88) |  0% (0) |         0% (0) |             0% (0) |
| `GL_EXT_texture_shadow_lod`           |       100% (16) |  0% (0) |         0% (0) |             0% (0) |
| `GL_ARB_shader_ballot`                |        100% (4) |  0% (0) |         0% (0) |             0% (0) |
| `GL_ARB_parallel_shader_compile`      |        100% (3) |  0% (0) |         0% (0) |             0% (0) |
| `GL_ARB_shader_texture_image_samples` |      75.00% (3) |  0% (0) |     25.00% (1) |             0% (0) |
| `GL_ARB_shader_viewport_layer_array`  |        100% (3) |  0% (0) |         0% (0) |             0% (0) |
| `GL_ARB_post_depth_coverage`          |        100% (2) |  0% (0) |         0% (0) |             0% (0) |
| `GL_ARB_texture_filter_minmax`        |          0% (0) |  0% (0) |       100% (5) |             0% (0) |
| `GL_EXT_fragment_shading_rate`        |          0% (0) |  0% (0) |   100% (1,067) |             0% (0) |
| **All extensions**                    |  68.06% (2,819) |  0% (0) | 31.75% (1,315) |          0.19% (8) |
| **Everything**                        | 91.63% (18,065) |  0% (0) |  7.26% (1,431) |        1.12% (220) |

- `GL_ARB_sparse_texture2`: the unsupported cases need multisample images. sparse multisample textures themselves work.
- `GL_ARB_sparse_texture`: the skipped cases are skipped on every driver with `GL_ARB_sparse_texture2`.
- `GL_ARB_texture_filter_minmax`: M5 or later only.
- `GL_EXT_fragment_shading_rate`: not offered, but the tests try it anyway.

the [other extensions gla adds](EXTENSIONS.md) have no Khronos tests, so gla's own tests cover them (plus `KHR-Single-GL45` for subgroups).

## piglit

piglit's `quick` profile covers a lot more than the CTS: compatibility contexts, fixed function, display lists, and glsl compiler edge cases. 
gla is compared against apple's OpenGL rather than piglit's expectations, which follow mesa. subtest counts:

|          |    gla | Apple OpenGL |
|----------|-------:|-------------:|
| Passing  | 46,056 |       18,522 |
| Failing  |  3,321 |        5,828 |
| Crashing |     45 |          438 |
| Skipped  |  5,782 |       26,017 |

gla reports newer versions and more extensions, so about 20,000 more subtests run on it. 5,274 subtests that fail on apple pass on gla. 207 that pass on apple fail on gla, mostly GLSL compiler tests where gla is stricter or looser than apple.

## Fixes to the tests

these fail or skip on any driver as written, and are fixed for the runs above:

- CTS `direct_state_access.framebuffers_check_status` attaches a 3D texture's layer where it means the whole texture.
- CTS `direct_state_access.textures_image_query_errors` leaks a texture name that `geometry_shader.layered_fbo.fb_texture_invalid_value` then assumes is free.
- CTS `get_uniform` draws with no vertex array bound.
- CTS `texture_query_lod` needs a bigger window than the mustpass lists give it.
- CTS `GL_ARB_sparse_texture2` multisample cases write multisample images even when `GL_MAX_IMAGE_SAMPLES` is 0.
- piglit's `shader_runner` disables vertex arrays with no vertex array object bound in core profiles, which errors and fails the rest of the batch.
