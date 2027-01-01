# Model and texture credits

One line per asset: asset, author, source, licence.

## Buildings kit (`kit/`)

- `kit/rooms.webp` (24 shop, office and house interiors and window displays): made for this project, no outside models or photos; rendered in Blender by `tools/blender/kit_rooms.py`, packed by `tools/blender/kit_pack.py`.
- `kit/facades.json` (per-building survey: colours, openings, awnings, sign wording): written for this project from a visual survey of the street; descriptions only, no imagery.
- Shop signs and painted wall advertisements: drawn at load time in plain lettering with fonts already on the player's computer (`signAtlas` in `src/shaders.ts`); no logos.

## Player car (`car/`)

- `car/car.glb`, `car/cabin.glb`, `car/contact.png` (Subaru Impreza WRX saloon, 2006-07): modelled from scratch for this project with `tools/blender/car_body.py`, `car_parts.py`, `car_cabin.py` and `car_build.py`; no outside meshes or textures. Source: this repository. Licence: same as the project.
- Lettering on the car (plate, decals, tyres) is drawn at start-up by `src/carmodel.ts`; no image files. Subaru, COBB, GrimmSpeed, PERRIN and General are trademarks of their owners, shown only because they are on the real car.

## Second car (`magnum/`)

- `magnum/car.glb`, `magnum/cockpit.glb`, `magnum/contact.png` (Dodge Magnum R/T, 2005-07): modelled from scratch for this project with `tools/blender/mag_*.py`; no outside meshes or textures. Dodge, Magnum and HEMI are trademarks of their owners.

## Trees and undergrowth (`trees/`)

- Tree, shrub, grass and litter cards; all tree and shrub meshes: made for this project (`tools/blender/tree_cards.py`, `tree_atlas.py`, `tree_build.py`).
- pine_bark (ponderosa and gray pine bark): Dimitrios Savva, https://polyhaven.com/a/pine_bark, CC0
- jolcham_oak_bark_01 (live and black oak bark): Charlotte Baglioni, https://polyhaven.com/a/jolcham_oak_bark_01, CC0
- tree_bark_03 (blue oak bark): Rob Tuytel, https://polyhaven.com/a/tree_bark_03, CC0
- bark_brown_02 (fir and dead wood): Rob Tuytel, https://polyhaven.com/a/bark_brown_02, CC0
- bark_willow (manzanita, madrone, buckeye and street tree bark): Dario Barresi and Dimitrios Savva, https://polyhaven.com/a/bark_willow, CC0

## Old Town landmarks (`landmarks/`)

- `landmarks/*.glb` (firehouses no. 1 and 2, courthouse with its retaining walls and ivy, Old Town and downtown street fronts, Old Town Valero building and canopy, Cool shops and welcome sign, Claude Chana statue, street furniture): modelled for this project by script (`tools/blender/landmarks*.py`), no third-party geometry.
- `landmarks/tex/*.jpg`: generated for this project (`tools/blender/landmarks_tex.py`) from procedural noise plus brightness detail taken from the Poly Haven sets below, which are already in `public/tex`:
  - Weathered Brown Planks, Dimitrios Savva and Rico Cilliers, https://polyhaven.com/a/weathered_brown_planks, CC0
  - Brick Wall 001, Dimitrios Savva and Rob Tuytel, https://polyhaven.com/a/brick_wall_001, CC0
  - Rock Face 03, Dario Barresi and Rico Cilliers, https://polyhaven.com/a/rock_face_03, CC0
  - Painted Plaster Wall, Amal Kumar, https://polyhaven.com/a/painted_plaster_wall, CC0
  - Concrete Floor Worn 001, Dimitrios Savva and Rico Cilliers, https://polyhaven.com/a/concrete_floor_worn_001, CC0
- Raised lettering is geometry extruded from Inter (The Inter Project Authors, https://github.com/rsms/inter, SIL Open Font License 1.1) as bundled with Blender; the font file itself is not included.
- `landmarks/tex/t16.jpg` to `t20.jpg` (theatre marquee, clock face, shop signs, murals, welcome signs, Valero lettering) and `landmarks/tex/boards.jpg` (guide signs and banners): drawn for this project by script (`tools/blender/landmarks_decals.py`, `landmarks_boards.py`) with fonts installed on the author's Mac; no image files were copied. Shapes and wording follow what can be seen on the street; some shop names, prices and small print are made up.
- `landmarks/props.bin` (benches, barrels, bins, hydrant, planters, sign posts): modelled for this project by script (`tools/blender/landmarks_props.py`).
- Names and marks shown on landmark signs (Valero, State Theatre, Koffee Kup, River Valley Community Bank and the other businesses and public bodies) are trademarks of their owners. They appear only because the real street shows them; no endorsement is meant.

## Ground, river, rocks and sky

- Tarred Gravel (texture: public/tex/tarred_gravel_*), Dimitrios Savva, https://polyhaven.com/a/tarred_gravel, CC0
- Asphalt 01 (texture: public/tex/asphalt_01_*), Dario Barresi and Charlotte Baglioni, https://polyhaven.com/a/asphalt_01, CC0
- Forest Leaves 03 (texture: public/tex/forest_leaves_03_*), Rob Tuytel and Dimitrios Savva, https://polyhaven.com/a/forest_leaves_03, CC0
- Marble Cliff 05 (texture: public/tex/marble_cliff_05_*), Amal Kumar, https://polyhaven.com/a/marble_cliff_05, CC0
- Ganges River Pebbles (texture: public/tex/ganges_river_pebbles_*), Amal Kumar, https://polyhaven.com/a/ganges_river_pebbles, CC0
- River Small Rocks (texture: public/tex/river_small_rocks_*), Rob Tuytel and Rico Cilliers, https://polyhaven.com/a/river_small_rocks, CC0
- Lichen Rock (texture: public/tex/lichen_rock_*), Rico Cilliers, https://polyhaven.com/a/lichen_rock, CC0
- Rock Moss Set 01 (in public/models/rocks/rocks.glb, simplified), Kless Gyzen, https://polyhaven.com/a/rock_moss_set_01, CC0
- Rock Moss Set 02 (in public/models/rocks/rocks.glb, simplified), Kless Gyzen, https://polyhaven.com/a/rock_moss_set_02, CC0
- Namaqualand Boulder 03 (in public/models/rocks/rocks.glb, simplified), Jenelle van Heerden and Dario Barresi, https://polyhaven.com/a/namaqualand_boulder_03, CC0
- Namaqualand Boulder 05 (in public/models/rocks/rocks.glb, simplified), Jenelle van Heerden and Dario Barresi, https://polyhaven.com/a/namaqualand_boulder_05, CC0
- Boulder 01 (in public/models/rocks/rocks.glb, simplified), Rico Cilliers, https://polyhaven.com/a/boulder_01, CC0
- wear.png and clouds.jpg in public/tex: made for this project (tools/make_wear.py)

Street View and Google Maps were looked at for proportions, colours and wording only. No pixels from them, and no copied logos, are in these files.

## Petrol stations (`src/fuel.ts`, `src/fuelart.ts`)

- All station geometry, lettering, marks, pump faces and posters are drawn by our own code at start-up; no image files, no third-party meshes, no pixels from Street View or Google Maps (looked at for colours, wording and layout only).
- 76, Valero, Shell and V-Power, Chevron, Techron and ExtraMile, ARCO and ampm, Sinclair with its dinosaur and Dino Care, Gulf, Circle K, 7-Eleven, H&S and Power Market, Starbucks Coffee, Top Tier, and the names of the independent stations and their neighbours (Gas & Shop, Rowdy Randy's, Auburn Food & Gas, Custom Tops, Best Gas, Artistic Edge) are trademarks or names of their owners, redrawn by us only because the real places carry them. No connection to or approval by the owners.

## Roadside places on Highway 49, North Auburn (src/roadside.ts, src/roadsideart.ts, public/world/roadside.json)

- Shapes and sign faces: made for this project in code; lettering uses fonts already installed on the player's computer, none are included.
- Building outlines: OpenStreetMap contributors (https://www.openstreetmap.org/copyright, ODbL 1.0) and Microsoft Global ML Building Footprints (https://github.com/microsoft/GlobalMLBuildingFootprints, ODbL 1.0).
- Names and marks on these signs (Sierra Grill, Auburn Gold Country RV Park, nest, Mels, Miracle-Ear, Interstate RV, El Tapatio, Dutch Bros, Beach Hut Deli, Taco Tree, Auburn Tire, Firestone, Michelin, Heady, Honda) are trademarks of their owners and appear only because the signs stand beside the real road. This project has no connection with them.

## People on foot (`people/`)

- `people/people.bin`, `people/people.json`, `people/*.webp`: people made for this project with `tools/blender/people_cast.py`, `people_make.py`, `people_motion.py` and `people_pack.py`. Nobody real is modelled: faces and builds come from the sliders of MakeHuman's body model (MPFB 2 for Blender, https://static.makehumancommunity.org/mpfb.html; its base mesh, targets and rig are CC0, the add-on itself is not included).
- From the MakeHuman asset packs (https://static.makehumancommunity.org/assets/assetpacks.html), refitted, cropped, recoloured and simplified:
  - MakeHuman system assets (skins, eyes, eyebrows, eyelashes, hair short01, short02, ponytail01, afro01, male_casualsuit05, shoes01, shoes05): Data Collection AB, Joel Palmius and Jonas Hauquier, CC0
  - Male polo shirt: Namuhekam, CC0. Cargo pants: Cortu Johnstone, CC0. Ankle boots, male and female: MRT (toigo), CC0. Glasses frames 01: spamrakuen, CC0. Old sweater: janexx, CC0
  - Knitted sweater 01, Lusekofta, Male trousers 2, Patrol cap: Mindfront (Sweden), CC BY 4.0
  - Male shirt untucked, Jeans bootcut, Disco pants skinny, Sling purse, Grump hair, Male flat cap: Elvaerwyn, CC BY (flat cap: CC BY 4.0)
  - Handbag 01: punkduck, CC BY 4.0. Female tight jeans, Running shoes 01, Comfortable sneakers: punkduck, CC BY 3.0
- Movement: CMU Graphics Lab Motion Capture Database, http://mocap.cs.cmu.edu, free for all uses; "The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217." BVH conversion by Bruce Hahne (cgspeed), read from https://github.com/una-dinosauria/cmu-mocap. Recordings used: 02_01, 16_15, 16_35, 18_08, 19_08, 35_01, 37_01, 39_01, 82_08, 91_29, 111_28, 13_04, 14_31, 137_23, 137_28, 141_16.

## Other cars (`traffic/vehicles.bin`)
- 21 vehicles built from curves and measurements by `tools/blender/traffic_*.py`. No textures, no downloaded models, no brand badges; plates are invented. Photographs from Wikimedia Commons were looked at for proportions only (list in `docs/TRAFFIC.md`).

## Shop windows (`storefronts/`)

- `storefronts/goods.bin`, `goods.json` (goods for the windows and the walk), `labels.webp` (covers, labels, paintings), `rooms.webp`, `rooms_z.webp` (rooms and window displays): modelled, drawn and rendered for this project by script (`tools/blender/store_*.py`); no third-party geometry. The rooms use Brick Wall 001, Weathered Brown Planks, Painted Plaster Wall and Concrete Floor Worn 001 (Poly Haven, CC0, listed above).
- Names of real shops on the glass (`shops.json`, `survey/storefronts.json`) belong to their owners. Lettering, posters, neon and labels are our own drawings, not copies of the shops' logos.
- smoke, dust and mist flip-books in public/tex/fx: made for this project (own fluid simulation, tools/fx_fluid.py and tools/fx_sheets.py)

## Sounds (`public/sound/`)

Engine and exhaust of the three cars are cut from the recordings below into single engine cycles, sorted by revs and load, matched in tone and loudness and packed by `tools/sound/rec/pack.py`. Tire and road noises are short stretches packed by `tools/sound/rec/textures.py`. All are changed from the originals (cut, filtered, levelled, re-encoded). Only CC0 and CC BY recordings are used.

- `wrx.m4a` (Subaru flat four with an aftermarket exhaust)
  - "THE BEST EXHAUST EVER! SUBARU WRX/STi TOMEI EXPREME Ti" by Light Heart Media, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Subaru_WRX_STI_with_Tomei_exhaust_-_engine_and_exhaust_sound_(YouTube_t9X874j-g1E).opus
  - "WRX - Exhaust sounds" by ulose2piranha, CC0, https://freesound.org/people/ulose2piranha/sounds/273334/
- `magnum.m4a` (V8; no free recording of a 5.7 HEMI Magnum was found, so a Dodge Challenger SRT, also a HEMI V8, and two other V8s stand in)
  - "Dodge Challenger SRT" by JorisDJN, CC0, https://freesound.org/people/JorisDJN/sounds/760645/
  - "Corvette C5 INOX 2001.flac" by Galarne, CC0, https://freesound.org/people/Galarne/sounds/360451/
  - "5.0 V8 Ford Mustang GT pure sound" by Cestni dirkač, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Ford_Mustang_GT_(S550)_-_engine_and_exhaust_sound_(YouTube_2ceiDjGgpI8).opus
- `civic.m4a` (Honda four; no free recording of a D16Y8 Civic was found, so other Honda fours and one idle stand in)
  - "Civic Type R FN2 - stock exhaust sound" by Vigor, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Honda_Civic_Type_R_-_engine_and_exhaust_sound_(YouTube_qxhgUfPQ4Cc).opus
  - "Honda CRX Acceleration 0 to 130 Km/h" by Calvin MotorSport, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Honda_CR-X_-_engine_and_exhaust_sound_(YouTube_tgSYyBjm5Dc).opus
  - "Honda jazz 1.3 Acceleration 0_100" by Vasilis Ag, CC BY 3.0, https://commons.wikimedia.org/wiki/File:Honda_Jazz_-_engine_and_exhaust_sound_(YouTube_1sORWeClP4o).opus
  - "honda concerto.wav" by panta_rei, CC BY 4.0, https://freesound.org/people/panta_rei/sounds/115351/
  - "idle_mitsubishi_lancer_exhaust_rear_side.wav" by gladkiy, CC0, https://freesound.org/people/gladkiy/sounds/332387/
- `world.m4a` (tire squeal, tires rolling heard from outside, road roar in the cabin)
  - "Chrysler LHS tire squeal 04 (04-25-2009).wav" by audible-edge, CC0, https://freesound.org/people/audible-edge/sounds/71739/
  - "Car passing by Doppler Highway.wav" by HenKonen, CC0, https://freesound.org/people/HenKonen/sounds/682099/
  - "car pass fast 4 times.wav" by martian, CC0, https://freesound.org/people/martian/sounds/180324/
  - "car passing by.wav" by brunobegot, CC0, https://freesound.org/people/brunobegot/sounds/441881/
  - "over the bridge Highway drive interior" by gecop, CC0, https://freesound.org/people/gecop/sounds/521767/
- Everything else that is heard (turbo, gears, starter, wind, crashes, rain, birds, the engines of other cars) is computed in `src/sound/`.
