# The Last Minibus

**An open-world Hong Kong experience built with AI.** Giovanni Lion, 2026.

[Watch the film and explore the project](https://venetanji.github.io/the-last-minibus-film/) · [Giovanni Lion’s portfolio](https://giovannilion.link/)

You drive a red minibus on the night shift. A passenger asks for a bakery where you bought water an hour ago. When the wiper clears the glass, which shop will you see?

![The driving prototype on King's Road](kings.jpg)

## From street data to a playable street

1. **Build the road first.** Import 77,419 OpenStreetMap road ways and fit the surfaces to terrain, bridge and junction data. Stream nearby blocks as the bus moves. Keep measured street shapes separate from the visual finish.
2. **Check a real drive.** On Berwick Street in Sham Shui Po, recover camera motion from a driving sequence with COLMAP. Match the turns to the road graph. Fit the arch openings and canopy bays. Check the fit against images held out from the reconstruction. Only the game rendering appears here.
3. **Make a room from an image.** Estimate relative depth in 32 original shop images with Depth Anything 3. Triangulate the counters, stock and floor, split silhouettes and close hidden surfaces with inferred walls. Fit each opening to the building and pavement. Compare [left](shop-1.jpg), [front](shop-0.jpg) and [right](shop-2.jpg) views from Unreal.
4. **Give the street a silhouette.** Use the signboard register, restaurant licence locations and mapped amenities as clues. Typeset new Chinese and English lettering. Give the signs brackets, faces, edges and light. Test the projecting shapes against traffic and neighbouring structures.
5. **Drive the same routes again.** Check the road under the wheels, inspect the view from the cab and compare day and night. The version shown has 16,142 fitted shop openings. The same interior can appear in several places. These are plausible scenes, not an inventory of real tenants. Distant blocks, some road levels and details hidden in a single image still need work.

## What the commission would change

The driving prototype already has a working wiper and weather changes. The proposed story links the blade to passenger memories. We would compare the same scene and seed with a compatible image model alone and with a LocalHost LoRA. Clues that survive review with Hong Kong residents would travel between shop signs, delivery vans and paper bags. The LocalHost study and historical crossings are proposed work.

This repository contains the film, website and production method. The Unreal project and source assets are maintained separately.

## Credits

Game and film by Giovanni Lion. Unreal Engine. Original shop imagery made with BFL Studio. Image depth from [Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3). Street registration with [COLMAP](https://colmap.github.io/). [Driving reference](https://www.youtube.com/watch?v=_G-aeRynYtA&t=2666s). [Iansui](https://github.com/ButTaiwan/iansui) and Noto lettering.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Terrain, aerial photography, buildings, roads, trees, signboards and restaurant licence data © the Government of the Hong Kong SAR and relevant rights holders. Sources include the Lands Department, Civil Engineering and Development Department, Buildings Department, Transport Department, Highways Department, Leisure and Cultural Services Department and Food and Environmental Hygiene Department via [CSDI](https://portal.csdi.gov.hk/csdi-webpage/doc/TNC) and [DATA.GOV.HK](https://data.gov.hk/).
