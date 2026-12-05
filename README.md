# Chemistry Outfit No. 7

**Live:** https://droogia.github.io/chemistry-outfit-no-7/

A browser simulation of the **A. C. Gilbert Chemistry Outfit No. 7 (1954)**, with every chemical, test paper and piece of kit from the complete set kept by the Science History Institute. You can mix, heat, filter and flame-test as on a real 1950s kitchen table, in complete safety.

Version: **v1.3**

## What's in the box

- **21 amber bottles:** aluminum sulphate, ammonium chloride, borax, calcium carbonate, copper sulphate, ferrous and ferric ammonium sulphate, logwood, manganese sulphate, nickel ammonium sulphate, powdered charcoal, iron sulphide, iron and magnesium, sodium bicarbonate, carbonate, ferrocyanide and thiosulphate, sulphur, tannic acid, tartaric acid
- **11 test-tube chemicals:** calcium oxide, cobalt chloride, glycerine, sodium bisulphate, sodium bisulphite, sodium sulphocyanate, strontium nitrate, phenolphthalein, sodium iodide solution, powdered zinc, sodium silicate
- **Test papers:** red and blue litmus, Congo red, sulphide (lead acetate) paper, luminous calcium sulphide paper
- **From the kitchen:** water, vinegar, household ammonia, table salt, denatured alcohol, table sugar, glucose syrup, cornstarch, dish soap, aluminum foil, copper wire
- **Extras** (striped shelf, each tagged *too dangerous* or *too costly*): sodium and potassium metal, silver nitrate, lead nitrate, mercury(II) chloride, barium chloride, potassium permanganate, potassium and ammonium dichromate, sodium hydroxide, concentrated sulphuric, hydrochloric and nitric acids, 30% hydrogen peroxide, calcium carbide, iodine, luminol, uranyl nitrate

## Languages

An **English / Italiano** switch in the header translates the whole app:
- the interface;
- all 68 chemicals with their notes and flame tests;
- every reaction message and equation;
- the 42 manual experiments and the "About the set" tab;
- safety warnings and tube descriptions.

The notebook re-translates when you switch, and the choice is remembered.

## Graphics

- The bench is a lit scene: tiled wall, a window that turns to night in dark mode, a shelf of glassware, a wooden bench with grain, and a rack with shadows.
- The glass has highlights and edge shading. Liquids have a meniscus that wobbles when they fizz.
- Every solid is drawn as its real crystal habit, colour and grain size:
  - big blue copper sulphate prisms, pale violet iron-alum octahedra, dark purple permanganate needles, salt cubes, violet-black iodine flakes;
  - fine powders such as sulphur, charcoal and iron;
  - jelly-like hydroxides, curdy silver chloride and glittering golden lead iodide;
  - a sodium chunk, aluminum foil and a copper wire coil.
- A particle layer adds bubbles, falling precipitate, sparks, the spirit-lamp flame and coloured flame tests.
- Fumes have their proper colour and behaviour: white steam, grey smoke, black soot, and brown nitrogen dioxide, yellow-green chlorine and violet iodine vapour, which are heavy, tint the air in the tube and spill over the rim.
- An operator portrait shows the safety gear being worn.

## Safety gear

The operator has six items to put on: goggles, gloves, lab coat, dust mask, face shield and fume cupboard.

- Every chemical has a minimum kit.
- Each tube remembers what has gone into it, so pouring, filtering, heating or flame-testing it needs the kit for all of its contents.
- Heating needs goggles, plus the fume cupboard for anything that gives off nasty fumes.
- The simulator won't start an operation until the kit is on. Missing items flash.
- Every manual experiment lists its minimum kit, with a **Put on this set** button.

## Features

- Six test tubes in a rack, a spirit lamp, a wire loop and tongs for flame tests, pouring, filtering, and a delivery tube that carries gas from one tube into another
- An ion-based reaction engine with about 80 rules covering:
  - acids and bases, with indicators that react to pH
  - precipitates and colour complexes
  - redox reactions and metal displacement
  - gases
  - the effects of heat: boiling dry, decomposition, burning sulphur, iron + sulphur
- Unplanned mixtures behave plausibly too
- Notebook with every observation, plus equations in "Chemist's view"
- Manual with 20 experiments in the spirit of *Fun with Gilbert Chemistry*, plus 22 extras, including golden rain, the silver mirror and silver tree, the chemical chameleon, elephant's toothpaste, the iodine clock, the luminol glow, the sugar snake, the glycerine fire and the chemical volcano
- Lights out (UV lamp): luminol glows and uranyl salts fluoresce
- An info card for each chemical: what it was used for, and its hazards by today's standards
- Undo; keys `1`–`6` choose a tube, `W` adds water, `H` heats, `Esc` cancels

## Files

| File | Purpose |
| --- | --- |
| `chemistry-outfit-no-7.html` | The simulator (single self-contained file) |
| `index.html` | Helper that opens the simulator on GitHub Pages |

To run locally, open `chemistry-outfit-no-7.html` in a browser. Nothing to install.

## Notes

- Gilbert closed in 1967, so there is no 1970s Gilbert set. This 1954 box shows what later regulation removed from chemistry sets.
- The museum record lists "sodium bisulphide". Gilbert's own chemical list of the period has sodium bisulphite, and that is what is simulated.
- Colours, products and smells are true to life; amounts and speeds are simplified.
- Explosive demonstrations are deliberately not simulated.

## Sources

- [Chemistry set, Wikipedia](https://en.wikipedia.org/wiki/Chemistry_set)
- [Gilbert Chemistry Outfit no. 7, Science History Institute](https://digital.sciencehistory.org/works/db78tc833)

## Changelog

- **v1.3** (2026-12-06): English/Italian language switch with the full app translated

- **v1.2** (2026-12-05): new graphics, covering the bench scene, realistic glass and liquids, crystals with the right colour, shape and size, particle effects, coloured fumes and the operator portrait

- **v1.1** (2026-12-05): Extras shelf (19 chemicals that were too dangerous or too costly), 6 more kitchen items, safety gear required for every operation, 22 extra experiments, lights out / UV lamp

- **v1.0** (2026-12-05): first release
