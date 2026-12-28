# The Last Minibus

**An open-world Hong Kong experience built with AI.** Giovanni Lion, 2026.

[Watch the film and explore the project](https://venetanji.github.io/the-last-minibus-film/) · [Giovanni Lion’s portfolio](https://giovannilion.link/)

You drive a red minibus on the night shift. A passenger asks for a bakery where you bought water an hour ago. When the wiper clears the glass, which shop will you see?

![The driving prototype on King's Road](kings.jpg)

## Inside the 54-second film

- [00:05 · The taxi](https://venetanji.github.io/the-last-minibus-film/The-Last-Minibus.mp4?v=3#t=5). A tracking camera follows a red taxi around the corner. We cut back to the cab as its tail lights cross the yellow lines. The two pitches of the stop bell, G and D, return in the score.
- [00:25 · The shop](https://venetanji.github.io/the-last-minibus-film/The-Last-Minibus.mp4?v=3#t=25). We filmed the same approach in Unreal with two different tenants. The switch at 00:28 follows the blade frame by frame in the edit. The sound of the drive continues across the cut.
- [00:38 · The second bell](https://venetanji.github.io/the-last-minibus-film/The-Last-Minibus.mp4?v=3#t=38). The camera turns to the empty aisle. The last shots take us past the light boxes on Sha Tsui Road and onto the waterfront at first light.

The game rendered each driving sequence one frame at a time at 1920 × 1080. The film plays at 30 fps. We mixed the recorded engine, rain and glass sounds with an original score, then added the titles and colour grade. The playable wiper controls the weather. The passenger story and changing shop are a preview of the proposed game.

## From street data to a playable street

1. **Build the road first.** Import 77,419 OpenStreetMap road ways and fit the surfaces to terrain, bridge and junction data. Stream nearby blocks as the bus moves. Keep measured street shapes separate from the visual finish.
2. **Check a real drive.** On Berwick Street in Sham Shui Po, recover camera motion from a driving sequence with COLMAP. Match the turns to the road graph. Fit the arch openings and canopy bays. Check the fit against images held out from the reconstruction. Only the game rendering appears here.
3. **Make a room from an image.** Estimate relative depth in 32 original shop images with Depth Anything 3. Triangulate the counters, stock and floor, split silhouettes and close hidden surfaces with inferred walls. Fit each opening to the building and pavement. Compare [left](shop-1.jpg), [front](shop-0.jpg) and [right](shop-2.jpg) views from Unreal.
4. **Give the street a silhouette.** Use the signboard register, restaurant licence locations and mapped amenities as clues. Typeset new Chinese and English lettering. Give the signs brackets, faces, edges and light. Test the projecting shapes against traffic and neighbouring structures.
5. **Drive the same routes again.** Check the road under the wheels, inspect the view from the cab and compare day and night. The version shown has 16,142 fitted shop openings. The same interior can appear in several places. We invented the tenants. Distant blocks, some road levels and details hidden in a single image still need work.

## What the commission would change

The driving prototype already has a working wiper and weather changes. The proposed story links the blade to passenger memories. We would compare the same scene and seed with a compatible image model alone and with a LocalHost LoRA. Clues that survive review with Hong Kong residents would travel between shop signs, delivery vans and paper bags. The LocalHost study and historical crossings are proposed work.

This repository contains the film, website and production method. The Unreal project and source assets are maintained separately.

## Credits

Game and film by Giovanni Lion. Unreal Engine. Original shop imagery made with BFL Studio. Image depth from [Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3). Street registration with [COLMAP](https://colmap.github.io/). [Driving reference](https://www.youtube.com/watch?v=_G-aeRynYtA&t=2666s). [Iansui](https://github.com/ButTaiwan/iansui) and Noto lettering.

Vehicle references include [Toyota Crown Comfort dimensions](https://www.toyota-global.com/company/history_of_toyota/75years/vehicle_lineage/car/id60005626/index.html) and [Hong Kong public light bus interiors](https://commons.wikimedia.org/wiki/Category:Interiors_of_public_light_buses,_Hong_Kong). The game uses CC0 skies from Poly Haven, including [Overcast Soil](https://polyhaven.com/a/overcast_soil_puresky), [Festival Island Dusk](https://polyhaven.com/a/festival_island_dusk) and [Kloofendal 48d](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky). The film also uses Bebas Neue, DM Mono, DM Sans and Liberation Serif.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Terrain, aerial photography, buildings, roads, trees, signboards and restaurant licence data © the Government of the Hong Kong SAR and relevant rights holders. Sources include the Lands Department, Civil Engineering and Development Department, Buildings Department, Transport Department, Highways Department, Leisure and Cultural Services Department and Food and Environmental Hygiene Department via [CSDI](https://portal.csdi.gov.hk/csdi-webpage/doc/TNC) and [DATA.GOV.HK](https://data.gov.hk/).
