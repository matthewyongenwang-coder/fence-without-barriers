# Fence Without Barriers

An open-source, bolt-together wheelchair fencing frame for club training. It is designed to be built with a drill, a saw and common hand tools.

![The whole frame: two platforms joined by a bar](images/frame.png)

Wheelchair fencing needs a frame that holds both athletes' chairs at a fixed distance and angle. Commercial frames cost roughly $2,500 to $4,000 CAD, so almost no club in Canada owns one, and the people who would most want to try the sport never get the chance.

This design has two matching plywood platforms, one for each chair. Straps hold each chair to its platform. An aluminum bar joins the platforms and sets the fencing distance.

- **Limit:** 110 kg for a fencer and chair together.
- **Chairs:** 560 to 720 mm wide at the floor, with an axle tube between the big wheels.
- **Distance:** 16 settings, 25 mm apart.
- **Fencers:** right-handed or left-handed, on either platform.
- **Main materials:** two sheets of birch plywood, two 1000 mm lengths of 40 × 40 mm T-slot aluminum extrusion, ten ratchet straps, M8 bolts, rubber gym tile and an exercise mat.
- **Cost of materials:** $840.63 CAD before tax, at December 2026 prices. Shipping, tools and test weights are extra. See the [parts list](docs/parts-list.md).

## Status

**This frame is a computer model only. It has never been built or load-tested in real life.** No real lunge and no real chair has been measured.

On the computer, the frame met its targets for a 600 N push, about 61 kg. **The deck missed them for an 800 N sideways push.** The [testing page](docs/testing.md) has every result.

Design version: 0.1

## What is in this repository

| Where | What it is |
| --- | --- |
| [docs/assembly-guide.md](docs/assembly-guide.md) | How to measure, cut, drill, assemble and check the frame |
| [docs/parts-list.md](docs/parts-list.md) | Every part and material, with sizes and quantities |
| [docs/safety-and-checks.md](docs/safety-and-checks.md) | What the frame is for, and the checks before each session and each month |
| [docs/testing.md](docs/testing.md) | What was checked on the computer, and what was not |
| [cad/](cad/README.md) | The design files |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to report a problem or a real build |

## Quick start

1. Read [Safety and checks](docs/safety-and-checks.md).
2. Measure the real chairs. The [assembly guide](docs/assembly-guide.md#before-buying-or-cutting-measure-the-real-chairs) says what to measure.
3. Buy the items in the [parts list](docs/parts-list.md).
4. Follow the [assembly guide](docs/assembly-guide.md).
5. Do the angle check, and the pull test with empty, weighted chairs.
6. Have a certified fencing coach inspect the frame before anyone sits in it.

## Why another build guide

IWAS and a team from Imperial College London published a [free frame manual](https://parafencing.org/development/wheelchair-fencing-training-frame/) in 2017. It is a thorough piece of work, with full drawings and instructional videos.

It is also welded mild steel. Building it needs a welder, a pillar drill, and four custom bending rigs that have to be fabricated before a single frame part can be made. That is a machine shop, and a club that cannot afford a $3,000 frame usually does not have one either.

This design bolts, screws and glues together instead. There is no welding and no bending. The bars are standard lengths of extrusion that need no cutting, and the platforms are flat plywood. The design files are text with named sizes, so a club can change a size for a different chair and get new geometry without redrawing the frame.

One honest note on cost. No one has shown that this frame is cheaper to build than the Imperial design, and it may not be. What this design changes is who is able to build one at all.

## Safety

This frame holds a wheelchair with a person in it. A mistake in the design or the build can hurt someone.

- Do not use a frame built from these files until it has passed the pull test and a certified fencing coach has inspected it.
- Always use both platforms, joined by the bar with both distance bolts, with a fencer on each. One platform alone can tip.
- Nobody may be on either platform while the distance is changed.

This is a club training frame. World Para Fencing rule m.61 is what the design aims at. That is a goal, not an approval. Frames for official competition need the approval of World Para Fencing, and this frame does not have it.

Read [Safety and checks](docs/safety-and-checks.md) in full before building.

## Partner

Kingsway Fencing Academy, Vancouver, British Columbia. The first frame will be built for them and donated to them.

## Licence

The hardware design, meaning the CAD files, drawings, and bill of materials, is under the **CERN Open Hardware Licence Version 2, Strongly Reciprocal** (`CERN-OHL-S-2.0`). See [LICENSE](LICENSE).

The documentation, meaning the build guide and everything written here, is under **Creative Commons Attribution-ShareAlike 4.0** (`CC-BY-SA-4.0`). See [LICENSE-DOCS](LICENSE-DOCS).

In plain terms: build it, change it, share it, sell it if you want. If you distribute a modified version you have to publish your changes under the same terms and credit the original. Nobody gets to take this design closed.
