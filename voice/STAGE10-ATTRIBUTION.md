# Asset and reference record

## New autumn scene
- Original topography, mesh arrangement, houses, pergola, windmill and movement code authored for this project.
- Aesthetic inspiration: user-provided Facebook reel of South Styrian autumn countryside. No frames, audio or other reel assets are embedded.
- Tevy (CC0 asset catalogue): sugar maple, European beech, silver birch, pumpkin pile, young pumpkin vine, vine swag. Source models at https://tevy.dev/models/sugar-maple, https://tevy.dev/models/european-beech, https://tevy.dev/models/silver-birch, https://tevy.dev/models/pumpkin-pile, https://tevy.dev/models/young-pumpkin-vine, https://tevy.dev/models/vine-swag. Geometry was decompressed and dequantized for Godot; textures preserved; new materials/tints and placements authored locally.
- Photo ground, bark and stone textures reused from the prior Alpine stage (see source/alpine-attribution.md); plaster/larch from the previous villa scene (see source/villa-notes.md).

## Retail
See source/retail-attribution.md and source/clothing-sources.csv; four conflicting items are excluded. Rows in the exclusions JSON are audit records, not asset files. The raw original model source headers identify cortu_cargo_pants and cortu_jeans_shorts as AGPL3 despite a CC0 catalogue entry. The four output models are removed from catalogue and asset folder.

## Stage 08: Rotlaubtal
- Original geography, roadway, riverside village, masonry bridge, soil/grass transition shaders, forest distribution, wildlife behavior and continuous market hall.
- New aesthetic reference: https://www.facebook.com/reel/2446889359385241 (Ardennes-inspired autumn valley). No video frames or audio are embedded.
- Tevy CC0 1.0 rigged animal assets: [roe deer](https://tevy.dev/models/roe-deer), [red fox](https://tevy.dev/models/red-fox), [sheep](https://tevy.dev/models/sheep), [mountain hare](https://tevy.dev/models/mountain-hare), [hooded crow](https://tevy.dev/models/hooded-crow). v1 LOD0. Original textures/rigs retained; mesh compression decoded for import. Behavior, ground-following and habitat placement are original.
- Seasonal birch and beech diffuse variants derive from the existing CC0 Tevy models, with opacity/detail preserved. Previously imported CC0 terrain and masonry phototextures reused.
- Additional CC0 Tevy plant meshes: https://tevy.dev/models/common-reed, https://tevy.dev/models/wildflower-patch, https://tevy.dev/models/meadow-grass-patch, https://tevy.dev/models/red-rose-bush; cultivated rose plots, rough grass verges, and riparian reed clumps placed according to terrain.
- Animal coat variant textures preserve the original CC0 UV mapping and pattern while lifting dark midtones. Normal strength and roughness have been adjusted. The rigged assets are real-time game models, not photogrammetric animals.

## Stage 09: market and Lindquellau starter district
- CC0 photogrammetry from Poly Haven, with original PBR maps and metre-normalized stock dimensions: [apple](https://polyhaven.com/a/food_apple_01), [avocado](https://polyhaven.com/a/food_avocado_01), [ginger](https://polyhaven.com/a/food_ginger_01), [kiwi](https://polyhaven.com/a/food_kiwi_01), [lime](https://polyhaven.com/a/food_lime_01), [pomegranate](https://polyhaven.com/a/food_pomegranate_01). License: https://polyhaven.com/license.
- ShareTextures CC0 scans with original base colour, normal and roughness maps: https://www.sharetextures.com/models/3d-onion-1, https://www.sharetextures.com/models/3d-potatoes-1, https://www.sharetextures.com/models/3d-courgette-1, https://www.sharetextures.com/models/3d-carrot-1. Imported file receipts in source/stage09-asset-receipts.txt. Models scaled, oriented and re-exported as GLB.
- CC0 Tevy catalogue models (https://tevy.dev/models/): russet-pear, banana, small-orange-pumpkin, crusty-bread-loaf, lemon, strawberry, porcini-mushroom, wire-shopping-trolley, stacked-shopping-baskets, nested-shopping-trolley-row, pastry-display-case (v1), checkout-counter (v2), apartment-block (v2), village-house (v2), timber-frame-house, city-street-lamp, park-bench, city-bus and bus-stop (v1). Original meshes and PBR textures retained after decoding mesh compression. No commercial vehicle or clothing logo was intentionally introduced.
- Original models and material maps: tomato, pepper, cucumber, orange, garlic, egg carton, cheese and generic package products. Original shelf, bin and city layout, labels, stock placement, interactions and delivery job. Original source scripts included; previous-stage vehicle and clothing attributions remain applicable.
- No imagery, models, or soundtrack taken from a protected game or from social-media reels. The downloaded Innerscene placeholder files were rejected and not shipped.
