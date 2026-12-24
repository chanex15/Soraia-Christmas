# Soraia Christmas

A small, self-contained 3D house on a snowy Christmas morning. So walks through five rooms, finds five keys, unlocks five chests, reads five letters, and lights the tree.

Everything is in one `index.html`: markup, CSS, game logic, procedural textures, the house, the character, and the Three.js scene. No React, Vite, TypeScript, Node build step, or bundler is needed.

## Play

Open the deployed page, or serve the folder locally:

```bash
python3 -m http.server 8080
# http://localhost:8080
```

The page is fully static. Three.js is loaded from jsDelivr as an ES module, and the two fonts come from Google Fonts, so the first load needs a network connection. Fonts fall back to Georgia and the system sans if they cannot load.

## Controls

| | Desktop | Phone / tablet |
|---|---|---|
| Walk | Click the floor, or `W` `S` (walk forward/back where you look) and `A` `D` (sidestep) | Tap the floor, or push the left stick up |
| Turn and look | Move the cursor near a screen edge in first person, drag in other views, or use the left and right arrow keys | Drag, or push the left stick sideways to turn |
| Go to the next chest | `G` or the "Walk me there" button | The "Walk there" button |
| Take a key, unlock a chest | `E`, the prompt button, or click the key or chest | The action button, or tap the key or chest |
| Change view | `V` or the eye button | The eye button |
| Zoom | Mouse wheel | Not needed |
| Emotes | `Q` opens the picker. `1` to `4` play a gesture directly | Tap **Emotes** and choose a portrait |
| Sit / stand | Choose **Sit** or **Stand up**, or press `C` when shown | Tap the seat, then **Sit** or **Stand up** |
| Drawers and cabinets | Choose **Open** or **Close**, or press `R` when shown | Tap the drawer or cabinet, then **Open** or **Close** |
| Look at a wall portrait | Click its frame. Close with `Esc` or the X | Tap its frame, then the X to return |

In first person, the cursor is the aim point. Click a spot to walk there, or hold `W` to walk toward the cursor. The view stays still while the cursor is near the middle and turns when it nears an edge, faster the closer it gets.

Adjust **Look speed** at the bottom of the Letters drawer.

## Keys, chests and letters

Every letter is locked in a chest. Each chest has its own color, and only the key in the same color opens it. The key hides in the same room as its chest: on the floor, on a seat, or inside a cabinet that has to be opened first.

| Level | Room | Chest and key | Where the chest is | Where the key hides | Letter |
|---|---|---|---|---|---|
| 1 | Bedroom | Red | On the writing desk | On the floor at the foot of the bed | For my best friend |
| 2 | Hallway | Green | On the console under the wall lamp | On the hallway bench | Strong and caring |
| 3 | Lounge | Blue | On the coffee table | Inside the cabinet under the record player | You never give up |
| 4 | Kitchen | Gold | On the south counter by the mug | Inside the cupboard under the stove and kettle | How much you matter |
| 5 | Living room | Purple | Under the Christmas tree | On the sofa, next to the dog | My Christmas wish for you |

How it plays:

- The glowing marker and "Walk me there" lead to the current chest. Its floor ring wears the chest's color.
- Walk within reach of a key and the prompt changes to **Take the red key** (and so on). A key inside a cabinet only appears, and can only be taken, once the doors are open.
- At a chest without its key the prompt reads **Find the red key**. Pressing it the first time says the chest is locked. Pressing it again gives a plain hint about where to look.
- With the key, the prompt reads **Unlock the red chest**. The lid opens and the letter appears on its own, with a Continue button. The Letters drawer uses the same text-only reader.
- Keys can be picked up in any order, but the chests open in order, because the five letters are one message read from first to last.
- The five pips in the top bar are the key ring. Each has its chest's color: hollow means the key is not found, filled means the key is in hand, glowing means the chest is open.
- Clicking an opened chest shows its letter again. The Letters drawer does the same.

Later keys glint a little less and sit inside furniture, so the search gets harder as the levels go up.

## Views

- **First person** (default) and **Third person**: the eye button at the top right (or `V`) switches straight between these two. One click in third person always brings you back to first person.
- **Face to face**: press `F` or choose "Face to face with her" in the Letters drawer. `V`, `E` and `Esc` return to first person. `F` returns to the saved view.

## Her look

So has centre-parted chestnut waves, brown eyes, a nose hoop and stud, a green Fair Isle jumper, patterned leggings and fleece-lined boots. Her likeness is modelled and painted in code from the character sheets. The originals are not needed at runtime.

On the title screen or in the house, choose **Emotes** to try `1` Wave, `2` Laugh, `3` Surprise and `4` Shy. The picker thumbnails are rendered from the same model. Her facial expression and her arm and head movements animate together. The number keys also work while walking. When stationary, including when seated, she gets a temporary front-facing preview. Close the picker with the X, `Q` or `Esc` to return to the previous camera.

## Furniture

Click or tap a particular piece of furniture to walk up to it. This selects it but never opens it or sits So down. You can also walk up and face it with the movement controls. Confirm with the labelled button in the action bar. The `C` and `R` keys activate those same buttons only while they are visible and enabled. `E` is for keys and chests.

- **Seats:** bedroom desk chair, hall bench, both sides of the lounge sofa, kitchen stools, living-room armchair, sofa and pouf. Sitting switches to a side view. Drag to orbit, use `V` for seated first person, or stand by walking, pressing `C` or choosing **Stand up**.
- **Drawers:** the desk and bedside table, hall console, record cabinet and three kitchen drawers slide out with their contents. You can use the desk drawer while seated.
- **Cabinets:** the green cabinet with the clock beside the writing desk, the bedroom wardrobe, the record console, and the kitchen cupboards and island. Select the doors rather than the drawer above them. Open furniture stays open until you choose **Close**, reset progress or reload. The walking grid accounts for open drawers and floor-level doors.

Single-finger scrolling is allowed inside the Letters drawer and the letter modal. Page scroll, pull-to-refresh, and pinch zoom are blocked everywhere else.

## The five stops

1. **Bedroom.** Unlock the red chest on the desk beside the lamp. Letter: how special she is.
2. **Hallway / coat area.** Unlock the green chest on the console. The wall lamp above it comes on. Letter: she is strong and caring even when life has not been easy.
3. **Lounge / corner nook.** Unlock the blue chest on the coffee table. The record starts spinning when the room is finished. Letter: she never gives up.
4. **Kitchen.** Unlock the gold chest beside the steaming mug on the south counter. Letter: how much she matters to her family, her friends and herself.
5. **Living room.** Unlock the purple chest under the Christmas tree. The tree, gifts, and room fill with golden light, the snow outside gets a slow drift of golden flakes, and all five letters become available in the Letters drawer. Letter: a Christmas wish for her.

Each room turns on its own warm lamp and a new string of wall lights after its letter is read. Finishing a room also opens the next stop, moves the glowing target marker, rebuilds the floor guide motes, and starts the next set of sparks.

## Score and levels

The five stops are the five levels. Each level adds more sparks, moves them faster, widens their drift, and slightly tightens the pickup radius. Keys get harder to find. Sparks are optional, keys are not.

| Level | Room | Sparks | Key bonus | Room bonus | Drift radius | Base speed | Pickup radius |
|---|---|---|---|---|---|---|---|
| 1 | Bedroom | 4 | 200 | 500 | 0.12 m | 0.24 | 0.66 m |
| 2 | Hallway | 5 | 200 | 600 | 0.14 m | 0.32 | 0.63 m |
| 3 | Lounge | 6 | 200 | 700 | 0.16 m | 0.40 | 0.60 m |
| 4 | Kitchen | 7 | 200 | 800 | 0.18 m | 0.48 | 0.57 m |
| 5 | Living room | 8 | 200 | 900 | 0.20 m | 0.56 | 0.54 m |

Each spark is worth `100 x level` points. Touch devices get a small pickup allowance of +0.06 m. The HUD shows the current level, the key ring, whether the current key is found, the spark count for that room, and the total score. The finale shows the final score. The best possible total is 14,500.

Progress, score, found keys, and unlocked letters are saved to `localStorage` under `christmashouse.save.v1`. The subtle **Reset progress** control is at the bottom of the Letters drawer and asks for a second tap before clearing anything. A reset closes the chests and puts every key back.

## Assets and drop-in hooks

The game is playable with the built-in geometry, character and five different illustrated prints. Portraits are displayed on the walls only, not in letters or their replays.

### Wall photos

1. On the title screen choose **Wall photos**, then **Choose photos**. Select the pictures together or choose an individual room. The picker also supports drag-and-drop and pasting images.
2. Each distinct picture fills the next available room. The game compares small colour samples to skip copies, including copies with different filenames. Each frame fits its image without cropping or stretching it. The original illustrations stay in any unfilled frames.
3. Close the dialog to play. Photos are processed locally and saved in this browser, separately from progress. **Clear photos** removes the local selection. Resetting the story does not clear portraits.
4. Once all five rooms have a photo, choose **Download game**. Use the downloaded `index.html` as your site's entry file. The download contains the five pictures, not your saved game or your file names. The editor is hidden in that copy. Keep the original template to change photos later.

The picker makes JPEG copies up to 1,024 pixels on the longest side without uploading anything. Anyone with access to the personalized HTML can see the photos and the letters. Only deploy that copy where you intend to share them.

| Order | Room | Wall |
|---|---|---|
| 1 | Bedroom | Above the writing desk |
| 2 | Hallway | Above the shoe bench |
| 3 | Lounge | Above the record player |
| 4 | Kitchen | Above the counter by the mug |
| 5 | Living room | Above the sofa |

For a file-based setup instead of using the picker, set the JSON inside the `wallSources` element in `index.html` to five paths, for example `["./photos/1.jpg", "./photos/2.jpg", "./photos/3.jpg", "./photos/4.jpg", "./photos/5.jpg"]`. Include those files in the deployment. Paths must be same-origin. Leave `[]` to enable the editor.

### Character (`public/models/her.glb`)

Set this in `index.html` near the top of the module:

```js
herGLB: { enabled: true, mode: 'head' }
```

- `mode: 'head'` places `her.glb` in the head mount. It is auto-centred, scaled to about 0.46 m tall, and replaces the built-in face and hair. The body stays.
- `mode: 'full'` hides the built-in character and uses the GLB as the whole character, scaled to `height` metres (1.62 default) with its feet on the floor. You can set `rotationY` if your model faces the other way.
- Assumed forward is +Z. If the file is missing, the built-in character stays and a console warning is logged.

The animated face belongs to the built-in head. A custom head follows the neck but needs its own expression rig. The full-body model option is a visual replacement, not automatic animation retargeting. Keep the built-in rig enabled for the supplied gestures and seated poses.

Paths tried: `public/models/her.glb`, then `models/her.glb`.

### House (`public/models/house.glb`)

Set:

```js
houseGLB: { enabled: true, hideProcedural: true }
```

The model is rotated by `rotationY`, uniformly scaled to fit the 15.0 m by 11.8 m footprint, centred at x = -0.35, z = 0, and dropped onto the floor. With `hideProcedural: true` the built-in walls, floors, windows, and furniture are hidden, while the gameplay props (tree, lamps, chests, keys, record deck, garlands, and target markers) stay. The two keys that normally sit inside cabinets are then shown in the open, at the same spots.

Collision boxes, doorways, stops, and guide routes still follow the built-in floor plan. A replacement shell hides the built-in interactive furniture. A model with a different room layout needs matching edits to the floor-plan constants, `STOPS` markers/routes, the chest and key positions in `buildTreasure()`, and colliders in `index.html`. Paths tried: `public/models/house.glb`, then `models/house.glb`.

## Accessibility and motion

- `prefers-reduced-motion` removes the idle camera drift, slows the snow to about a third, softens pulse and twinkle amplitude, and opens chest lids without the swing.
- Every actionable control is at least 44 px tall, including drawer rows, and has a visible focus style.
- Overlays use dialog semantics and move focus to their primary action. `Escape` closes the Letters drawer, the finale, and review letters.
- The current key and chest are named by color in words, in the prompt, the top bar and the messages, so the match does not depend on telling the colors apart.
- Letters scroll in one column with a separate footer for Continue or Close. The reading pane can be reached with the keyboard.

## Project structure

```
index.html          all markup, CSS, and the Three.js game module
vercel.json         optional static cache headers for .glb and .webp
README.md
public/
  models/           optional: her.glb, house.glb
photos/             optional: files explicitly listed in wallSources
```

`public/` is optional and is not created by the starter. On a plain root deployment, a file at `public/models/her.glb` is served at `/public/models/her.glb`, which is exactly the first URL the hooks try.

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework preset: **Other**. Build command: leave empty. Output directory: leave empty or `/`.
4. Deploy. There is no build step and no server code.

`vercel.json` is optional. It adds `cleanUrls` and long-lived cache headers for `.glb` files and one-week caching for `.webp` photos. Delete it if you prefer Vercel defaults.

## Implementation notes

- Renderer: `devicePixelRatio` is capped at 2. On touch devices the pixel ratio steps down automatically if the frame rate stays below about 38 fps. Antialiasing is skipped on high-density touch screens.
- Controls: camera-relative movement, first-person mouse look, a floating virtual stick, and tap-to-walk using a small grid path around walls and furniture.
- Camera: in third person, walls between the camera and So are briefly hidden. In first person and face to face the ceiling is shown.
- Mirror: it renders a second view only while you are in the bedroom.
- Audio: click the record player to play music. Put your own track at `audio/christmas.mp3`. Without a file, a soft music-box tune plays. Nothing autoplays.
- Browser support: current Chrome, Safari, Firefox, and Edge with WebGL enabled. The scene uses simple Lambert-shaded meshes, no shadow maps, capped pixel density, and an adaptive pixel ratio on touch devices to stay usable on slower GPUs.
- Letters live in the `STOPS` array in `index.html`. Each stop has `room`, `title`, and an array of `letter` paragraphs. `salute: true` emphasizes the first paragraph as a greeting.
- Keys and chests: colors, names and hints are in the `KEYS` array. Chest and key positions are in `buildTreasure()`.
