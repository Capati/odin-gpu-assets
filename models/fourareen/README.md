# "Venus", a Shetland fourareen

- Author: Scottish Maritime Museum (https://sketchfab.com/ScottishMaritimeMuseum)
- Source: https://sketchfab.com/3d-models/venus-a-shetland-fourareen-ce4d6915e1d041459e08f2d8da521e86
- License: CC0 1.0 (see `LICENSE.txt`)

## Model

`scene.gltf` and `scene.bin` are the unmodified model files from the museum's
Sketchfab download. The tutorial loads them at runtime with `utils/gltf`.

The glTF JSON still references the original PNG texture names; the KTX2 files in
`textures/` replace those images at runtime. The mesh has two primitives,
49,996 triangles, per-vertex tangents and two UV sets. Base color uses
`TEXCOORD_0` and the normal map uses `TEXCOORD_1`.

## Textures

The textures are converted from the same download, which contains
`textures/Material_25_baseColor.png` (4096x4096 RGB) and
`textures/Material_25_normal.png` (2048x2048 RGB).

| File | Source | Conversion |
| --- | --- | --- |
| `textures/fourareen_basecolor.ktx2` | `Material_25_baseColor.png` | 1024x1024 RGBA8 sRGB, 11 mip levels, zstd supercompressed |
| `textures/fourareen_normal.ktx2` | `Material_25_normal.png` | 1024x1024 RGBA8 linear, 11 mip levels, zstd supercompressed, normals normalized |
| `previews/fourareen_basecolor.webp` | base color KTX2 level 0 | 1024x1024 WebP, quality 90 |
| `previews/fourareen_normal.webp` | normal KTX2 level 0 | 1024x1024 lossless WebP |

The KTX2 files are the runtime tutorial textures. The WebP files are previews
for the website and are not loaded by the tutorial.

Generated with KTX-Software 4.4.2:

```sh
ktx create --format R8G8B8A8_SRGB --width 1024 --height 1024 \
  --generate-mipmap --assign-tf srgb --zstd 18 \
  Material_25_baseColor.png fourareen_basecolor.ktx2

ktx create --format R8G8B8A8_UNORM --width 1024 --height 1024 \
  --generate-mipmap --assign-tf linear --normalize --zstd 18 \
  Material_25_normal.png fourareen_normal.ktx2
```

The base color and normals keep the source row order, so the glTF UVs still
match.
