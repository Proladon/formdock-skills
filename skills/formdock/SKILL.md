---
name: formdock
description: Model and animate spaceships in Formdock through its MCP tools. Use when the user wants a ship, aircraft or mechanical part built, reworked, detailed or made to move in Formdock, or when connecting an agent to it.
---

# Formdock

The `guide` tool is the reference for coordinates, sections, faces and colours. This skill is the process: a ship is judged by its **silhouette** first, then its **secondary forms**, then its **surface**. Finish each stage before the next, because reworking a body discards the detail on it.

## 0. Connect

Look for the Formdock tools (`guide`, `add_parts`, `screenshot`…). When they are missing, the `formdock` server is not signed in or not installed. Tell the user to sign in to it first: `/mcp` in Claude Code, `codex mcp login formdock` for Codex, `/mcp auth formdock` in Gemini CLI. When there is no such server: open Formdock and sign in, press **AI** at the top right, follow the steps shown there, and restart the agent. The page needs its connection switched on in the same **AI** window. When a tool answers that no page is connected, the tab was closed or uses another account: ask the user to open it, signed in with the account they gave access with.

Done when `guide` and `get_project` have both answered.

## 1. Brief

Settle these from the request, choosing yourself what the user left open:

- **Role and size**: length, width and height in metres.
- **One idea** that makes this ship recognisable from its outline alone: forward-swept wings, a split nose, a slab hull with a cut-out belly.
- **New or existing**: `new_project` replaces the open ship. When the open one is more than a template, ask first.
- **Part list**: one line per part with its position. What moves or repeats is its own part.

| Role        | Length  | Width : length | Hull                                      | Typical parts                               |
| ----------- | ------- | -------------- | ----------------------------------------- | ------------------------------------------- |
| Interceptor | 10-14 m | 0.6-0.8        | slim, long nose, widest behind the middle | swept wings, 1-2 engines, twin fins         |
| Heavy       | 16-24 m | 0.9-1.3        | wide and flat, top_w near w               | thick wings, 4 engines in pods, turrets     |
| Gunship     | 12-16 m | 0.7-0.9        | deep belly, blunt nose                    | stub wings, side engines, chin gun          |
| Freighter   | 20-40 m | 0.4-0.6        | boxy with chamfers, constant middle       | cargo blocks, side engine blocks, bridge    |
| Racer       | 6-10 m  | 0.5-0.7        | needle, smooth: 1                         | one oversized engine, tiny fins, big intake |

## 2. Silhouette

Build every main body in one `add_parts` call, in plain colour: hull, wings, engines, canopy. Leave treatments and fittings for later.

- Give the hull 5-7 sections, and let width and height peak at different z. That is what separates a hull from a box or a cigar.
- Vary the scale: one dominant mass, two or three medium ones, a few small.
- Let bodies sink into each other by 10-20 % of their size.

Take four clay screenshots: `persp`, `top`, `side`, `back`. Compare each with the brief and correct with `edit_part`.

Done when the one idea reads in the `top` or `side` picture, nothing floats, and the rear looks as designed as the front.

## 3. Secondary forms

Add what breaks up the big surfaces: intakes and bays (`cut` bodies), spine, pylons, nozzles as separate rings, cockpit glass, fairings where wings meet the hull.

- A cutter needs to stick out of the surface it opens. Put something inside a bay: a `greeble` floor or a small body.
- Aim a cutter with `cuts` when other bodies of the part have to stay whole.

Take pictures from above and from `bottom`. Done when every cut shows as an opening and each side of the ship has something to look at.

## 4. Surface

1. **Colour**: main colour on about 70 %, second on about 25 %, accent on about 5 %, placed where it explains something: leading edges, intake lips, nose band.
2. **Treatments** on 5-10 chosen faces, clustered around engines, spine and belly. Leave large calm areas between them.
3. **Seam lines** (`lines` of a body): 2-6 long ones that explain how the hull is put together: around the nose, along the spine, around a hatch or an engine. They cross faces at one width. Let ends meet other lines instead of stopping in the open.
4. **Fittings and decals**: 5-12, each with a reason to be there. Read the `warnings` in the answer; a fitting that missed is not on the ship.
5. **`set_style` with `auto_detail`** last, once: level 0.3 for sleek, 0.5 for military, 0.7 for industrial.

Done when `real` screenshots from `persp`, `back` and `bottom` all hold up.

## 5. Movement

Only when the brief has something that moves. Work through one moving part at a time:

1. It is a part of its own, modelled at rest: doors closed, gear extended. What rides on it is attached with `attach_to`.
2. `set_joint`, then read `positions` in the answer: the box at the far end shows whether it went the right way. If not, turn `axis` around.
3. Link what always moves together with `follow`, so one track drives all of it.
4. `set_action` with a name that says what happens ("Open bay", "Gear up"). Stagger the tracks: doors first, then what comes out of them. Real mechanisms take 1.5-4 s.
5. Take a screenshot at the end and at one third of the action, close up with `parts`.

Done when nothing passes through the hull on the way and every part arrives where it should.

## 6. Hand over

Tell the user what was built and that saving to the cloud and exporting (GLB, FBX, OBJ, STL) are buttons in the page. Actions can be played there under 活動 and are part of the GLB file. Hydraulic struts are added in the page, also under 活動.

## When something goes wrong

- **Looks different than expected**: `get_part` with `faces: true` shows the actual numbers. Correct from those.
- **A change made it worse**: `undo` takes one tool call back. The user may have edited in between; `get_project` tells.
- **Too heavy** (`triangles` above 400,000): lower `auto_detail` and `count` first.
- **Ids are gone after `undo` or a reload**: read `get_project` again.
