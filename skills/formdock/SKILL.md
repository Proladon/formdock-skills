---
name: formdock
description: Model spaceships in Formdock through its MCP tools. Use when the user wants a ship, aircraft or mechanical part built, reworked, detailed or given an interior in Formdock, or when connecting an agent to it.
---

# Formdock

The `guide` tool is the reference for coordinates, shapes, selecting faces and real sizes. This skill is the process: a ship is judged by its **silhouette** first, then its **secondary forms**, its **interior**, then its **surface**. Finish each stage before the next, because changing a body can take away what was on its faces.

## 0. Connect

Look for the Formdock tools (`guide`, `add_bodies`, `screenshot`…). When they are missing, the `formdock` server is not signed in or not installed. Tell the user to sign in to it first: `/mcp` in Claude Code, `codex mcp login formdock` for Codex, `/mcp auth formdock` in Gemini CLI. When there is no such server: open Formdock and sign in, press **AI** at the top right, follow the steps shown there, and restart the agent. The page needs its connection switched on in the same **AI** window. When a tool answers that no page is connected, the tab was closed or uses another account: ask the user to open it, signed in with the account they gave access with.

Done when `guide` and `get_scene` have both answered.

## 1. Brief

Settle these from the request, choosing yourself what the user left open:

- **Role and size**: length, width and height in metres.
- **One idea** that makes this ship recognisable from its outline alone: forward-swept wings, a split nose, a slab hull with a cut-out belly.
- **New or existing**: `new_scene` clears what is open. When there is more than a single cube, ask first.
- **Rooms**: the ships are for a game where people walk around in them. List the rooms with their size, the doors between them, and for every door, hatch and window in the hull the room behind it. Cargo is counted in crates of 2 m. The hull has to be large enough for this list, so settle it before the outline.
- **Body list**: one line per body with its position and a name. What repeats or should open later is a body of its own.

| Role        | Length  | Width : length | Hull                                      | Typical bodies                              |
| ----------- | ------- | -------------- | ----------------------------------------- | ------------------------------------------- |
| Interceptor | 10-14 m | 0.6-0.8        | slim, long nose, widest behind the middle | swept wings, 1-2 engines, twin fins         |
| Heavy       | 16-24 m | 0.9-1.3        | wide and flat                             | thick wings, 4 engines in pods, turrets     |
| Gunship     | 12-16 m | 0.7-0.9        | deep belly, blunt nose                    | stub wings, side engines, chin gun          |
| Freighter   | 20-40 m | 0.4-0.6        | boxy with chamfers, constant middle       | cargo blocks, side engine blocks, bridge    |
| Racer       | 6-10 m  | 0.5-0.7        | needle, smooth                            | one oversized engine, tiny fins, big intake |

## 2. Silhouette

Build every main body in one `add_bodies` call: hull, wings, engines, canopy.

- Give the hull 4-7 sections, and let width and height peak at different places. That is what separates a hull from a box or a cigar.
- Vary the scale: one dominant mass, two or three medium ones, a few small.
- Let bodies sink into each other by 10-20 % of their size.

Take four screenshots: `persp`, `top`, `right`, `back`. Compare each with the brief. Correct small things with `edit_mesh` and `place_objects`; when a body has the wrong shape, `remove` it and build it again.

Done when the one idea reads in the `top` or `right` picture, nothing floats, and the rear looks as designed as the front.

## 3. Secondary forms

Relief does the work here, not colour. Add what breaks up the big surfaces: intakes and bays (bodies with `how: "cut"`, or `combine`), spine, pylons, nozzles as separate rings, fairings where wings meet the hull.

- A cutter needs to stick out of the surface it opens. Put something inside a bay: a small body or a detail.
- Armour plates: inset a face, then extrude it a few centimetres.
- Round or bevel the long edges now, big radius first.

Take pictures from above and from `bottom`. Done when every cut shows as an opening and each side of the ship has something to look at.

## 4. Interior

The `guide` has the real sizes under Interior. Do this before the surface.

1. Hollow the hull: one cutter per room, one per doorway, all with their bottom at floor level.
2. Furniture, consoles and lights are bodies of their own. Each room shows what it is for: seats and console, bunks, a reactor, lashing rails.
3. Doors, hatches and ramps are separate bodies, modelled closed. They cannot move yet.
4. Look: `screenshot` with `cut` from `top` and from `right`, then `inside` at eye height in every room.
5. Walk: `check_walk` from the ground or the docking port to every room, leaving the doors out with `without`, then with them in place.

Done when every room is reached without the doors and none with them, every opening in the hull has its room, and a crate fits through the cargo door.

## 5. Surface

1. **Grooves** (`add_grooves`): 2-6 long seams that explain how the hull is put together: around the nose, along the spine, around a hatch or an engine. Let ends meet other seams instead of stopping in the open.
2. **Details and parts** (`add_details`): 5-15, clustered around engines, spine and belly, each with a reason to be there. Leave large calm areas between them.
3. **Decals**: a number, a mark and a few warnings. Keep them few.

4. **Colour** (`paint`): pick a scheme, then the second colour for wings or belly, glass for the canopy, metal for engines, glow for lights. The accent only in a few small places.

Read the `warnings` in every answer: a detail that could not be cut stays a picture.

Done when screenshots from `persp`, `back` and `bottom` all hold up.

## 6. Hand over

Tell the user what was built, and what Formdock cannot do yet when they asked for it: moving parts and animation, saving to the cloud and exporting. The scene is kept in their browser.

## When something goes wrong

- **Looks different than expected**: `get_object` shows the actual faces and edges with their place. Correct from those.
- **Something refuses**: the message says which item and why, and nothing was changed. Take a smaller radius or depth, or select more exactly with `near` and `in`.
- **A change made it worse**: `undo` takes one tool call back. The user may have edited in between; `get_scene` tells.
- **Strange holes or flicker**: `screenshot` with style `facing` shows faces that are inside out, and `get_scene` lists overlaps.
- **Ids are gone after `undo` or a reload**: read `get_scene` again.
