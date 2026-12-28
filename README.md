# UltraHDR test images for darktable

**[Compare the images online](https://mikayex.github.io/darktable-ultrahdr-tests/)**

RAW files, darktable edits and exports I used to compare two ways of making UltraHDR JPEGs (a normal SDR JPEG plus a gain map):

- the native export from [PR #21458](https://github.com/darktable-org/darktable/pull/21458)
- my Lua script, [dt_ultrahdr](https://github.com/Mikayex/dt_ultrahdr)

The design discussion is in [RFC #23635](https://github.com/darktable-org/darktable/issues/23635). The RAWs and XMPs are here so you can try your own edits or another export method.

## Files

For each photo:

| File | |
|---|---|
| `NAME.CR2` / `.ARW` + `.xmp` | RAW and edit |
| `output/NAME_SDR.jpg` | normal JPEG export |
| `output/NAME_UHDR_PR21458.jpg` | UltraHDR from the PR |
| `output/NAME_UHDR_script.jpg` | UltraHDR from my script |

`IMG_9010` has two edits. The files ending with `_v2` come from `IMG_9010_01.CR2.xmp`.

## Photos

| Photo | Content |
|---|---|
| `IMG_0636` | Cat in autumn leaves, backlit |
| `IMG_1326` | Cat in front of a bright window |
| `IMG_8252` | Moon in a dark sky, the light source is directly in the frame |
| `IMG_9010` | Dog in front of very bright rocks, see below |
| `IMG_9065` | Mountain lake with clouds |
| `IMG_9685` | Cat on grass, low contrast background |
| `hlrecovery` | Harbour with a bright cloudy sky |
| `mire1` | Studio shot with a colour chart and saturated colours |

`hlrecovery.arw` and `mire1.cr2` are not mine, they come from the [darktable integration tests](https://github.com/darktable-org/darktable-tests/tree/master/images).

## The dog photo

The first edit of `IMG_9010` looks fine in SDR but is broken in HDR, with both the PR and the script: the bright rocks turn grey, a bit like a negative.

The gain map is not the problem. This edit uses *shadows and highlights* and *velvia*, which run after Sigmoid and expect SDR values. The first one darkens what is above SDR white, the second one clips it.

The `_v2` edit is the same with these two modules turned off, and the rocks are bright as expected. I kept both because it's easy to miss without an HDR screen.

## Export settings

- darktable built from the PR branch (`5cc3fb68cf`)
- Sigmoid with "follow output peak" enabled
- HDR peak luminance: 1000 nits
- JPEG quality: 95
- Gain map quality: 95
- Gain map size: full size, no downsampling
- Image size: full size, sRGB for the SDR image

The SDR and HDR versions come from the same edit, only the output peak changes.

## Known issues

- **Missing metadata:** the PR files have no XMP or IPTC (creator, rights, darktable history...), only EXIF. libultrahdr currently drops the XMP, see [libultrahdr #469](https://github.com/google/libultrahdr/issues/469). The script files keep it because the script uses libultrahdr 1.4.0.
- **Modules not ready for HDR:** *velvia* and *shadows and highlights* break the HDR version, see the dog photo. Other modules running after Sigmoid may have the same kind of problem, I haven't tested them all.
- **No warning:** darktable doesn't tell you when an edit uses one of these modules with an HDR output.
- **Script and darktable versions:** the script renders the HDR version with `darktable-cli`. It must be the same version as the darktable you export from, otherwise the two versions can differ (with 5.8.0 and the PR build, I got brighter corners on `IMG_9065`).
- **CPU and GPU:** the edge of the moon in `IMG_8252` doesn't render exactly the same with and without OpenCL. I don't know which module causes it.

## Viewing

The [comparison page](https://mikayex.github.io/darktable-ultrahdr-tests/) lets you compare the three versions of each photo (switch, slider or side by side). It also works from a local copy of this repository, just open `index.html` in a browser.

You need an HDR screen and a viewer that supports gain maps, otherwise you'll only see the SDR version. Google Photos on Android works. The files only have ISO 21496-1 gain map metadata, so older viewers and browsers may show them in SDR. Viewers don't all render gain maps the same way, so check in a second one if the colours look off.

## License

My photos, edits and exports are under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). This doesn't cover `hlrecovery` and `mire1`, which are not mine. See [LICENSE](LICENSE).
