# Testing

**All results on this page are computer estimates.** No real frame has been built, no real lunge has been measured, and no real chair has been measured.

## In short

- With a 600 N push, sideways or backward, the deck met its strength and movement targets. By a rough estimate, so did the bar.
- **With an 800 N sideways push, the deck missed its targets.**
- The limit for this design is a fencer and chair of 110 kg together, and a push of 600 N, about 61 kg.

## What the lunge cases assume

- The fencer and chair weigh 110 kg together, and 60 % of the fencer leans 0.25 m.
- The push is 0.9 m high.
- The other platform is occupied and joined.
- The plywood has lost 20 % of its strength and 10 % of its stiffness, to allow for damp or knots.

## Results

The **strength factor** is how many times the load the part could take before it reaches its limit. The target is 2 or more. The movement limits were chosen for this design and do not come from a rule.

| Case and file | Loads in the file | Strength factor | Movement | Target met? |
| --- | --- | --- | --- | --- |
| Deck, 600 N sideways (`straps.test.txt`) | Low side rear wheel 1853 N down, axle strap 774 N up, bar 457 N down on the deck edge, inner bar bolt 350 N up | 5.47 | Corner lifts 5.1 mm. Limit 6 mm | Yes |
| The same, with the thinnest allowed under layer, 11.5 mm | The same | 5.29 | Corner lifts 5.4 mm. Limit 6 mm | Yes |
| **Deck, 800 N sideways (`straps_800.test.txt`)** | Low side rear wheel 2205 N down, axle strap 1126 N up, bar 984 N down on the deck edge, inner bar bolt 754 N up | **1.62** | **Corner lifts 10.8 mm. Limit 6 mm** | **NO. Missed both** |
| Deck, 600 N backward (`pullback.test.txt`) | Each rear wheel 1422 N down, each front strap 882 N up, bar 429 N down on the deck edge, inner bar bolt 328 N up | 3.13 | Front edge lifts 7.9 mm. Limit 20 mm | Yes |
| Deck, lunge pressing down on one side (`lunge.test.txt`) | Rear wheel 1150 N down, front wheel 765 N down | 10.3 | 0.37 mm. Limit 4 mm | Yes |
| Ramp, rolling up (`ramp.test.txt`) | 650 N down at each of two wheels | 4.21 | 0.11 mm. Limit 4 mm | Yes |
| Wheel stop, rolling into it (`bump.test.txt`) | 1000 N forward from each small wheel | 4.84 | 0.01 mm. Limit 2 mm | Yes |
| Side guide, wheel pushing it (`guide.test.txt`) | 1000 N sideways from the tire | 4.86 | 0.03 mm. Limit 2 mm | Yes |
| Bar, 600 N sideways (`lean.test.txt`) | Other platform 107 N down near the far end | 4.9, rough | 3.2 mm. Limit 15 mm | Yes, by a rough estimate |
| Bar, 800 N sideways (`lean_800.test.txt`) | Other platform 229 N down near the far end | 2.5, rough | 6.6 mm. Limit 15 mm | Yes, by a rough estimate |
| Bar, 100 kg standing on the end (`step.test.txt`) | 981 N down, 970 mm from the deck end | 2.1, rough | 1.5 mm. Limit 15 mm | Only just, by a rough estimate |
| Bar, 100 kg standing mid-bar (`midstep.test.txt`) | 981 N down, 490 mm from the deck end | 3.9, rough | 0.5 mm. Limit 15 mm | Yes, by a rough estimate |

- The 600 N push is a judged hard lunge, not a measured one.
- The 6 mm lift limit is about half a degree of chair tilt.
- The bar results are rough because its thin walls are hard to model.
- Each deck case for 600 N or 800 N also counts 190 N for the deck and what is on it.
- The bar is not a step. Those two cases are there in case someone steps on it by accident.

### Tipping and sliding

These are hand calculations.

- One platform alone starts to lift at about 460 to 490 N sideways, or 625 N backward. **That is less than the 600 N design push sideways, so one platform must never be used alone.**
- With both platforms joined and occupied, one half of the frame starts to swing at about 680 N, and the whole frame starts to slide at about 1370 N. A dusty floor lowers both.

### Do the parts fit?

The model was checked for parts that overlap in 16 settings: the closest and farthest distance, the narrowest and widest chair, and all four pairs of right-handed and left-handed fencers. No overlaps were found.

By hand calculation, marking errors of 1.5 mm keep the chair angle between 105.3 and 114.3 degrees. The aim is 110 ± 5 degrees.

### Wear over time

A separate calculation used 200 lunges a session, 3 sessions a week, for 5 years.

- Ordinary lunges stayed under the level where repeated loads crack the aluminum.
- Frequent very hard lunges could shorten the life of the bar.
- The effects of glue ageing, damp and sunlight cannot be predicted.

That is why the [regular checks](safety-and-checks.md) matter.

## What was not tested

- **Anything in real life.**
- **The straps, ratchets, bolts, nuts, screws and glue.** The cases use the pull of the straps and bolts on the wood and metal. They do not check whether these parts slip, stretch or break.
- **The whole frame at once.** Each strength case checks one part.
- **Sudden blows.** The loads are steady. A real lunge is quick.
- **Mistakes in cutting, gluing and drilling.**
- **Differences between materials.** Real plywood and extrusion vary from shop to shop.

The pull test in the [assembly guide](assembly-guide.md#check-before-anyone-sits-in-it) is one simple check of a finished frame. It does not replace the coach inspection or the regular checks.
