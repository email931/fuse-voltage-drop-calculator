# Fuse voltage drop calculator

Estimate the current flowing through an automotive fuse from the millivolt drop measured across it, without opening the circuit. Built for 12 V vehicle circuits and for classroom use on Chromebooks and phones.

**Open it:** https://email931.github.io/fuse-voltage-drop-calculator/

## How to use it

1. Choose the fuse type: Standard (ATO/ATC), Mini, Micro2, Maxi, JCase or Glass (AGC).
2. Choose the amperage.
3. Measure the voltage across the fuse's test points with a meter on the millivolt range, and enter it.

The page shows one **estimated** current and works it out with Ohm's law, I = V ÷ R, using that fuse's resistance.

## How the estimate works

A fuse is a small resistor, so the current through it is the voltage across it divided by its resistance. Its resistance isn't fixed, though: it rises as the fuse heats up under load.

For each fuse the manufacturers publish two figures:

- **Cold resistance**, measured at low current.
- **Voltage drop at full rated current**, which gives the resistance when the fuse is hot.

The calculator assumes the resistance climbs between these two points with the square of the current (the heat in the fuse goes up with current²), and solves for the current that matches the reading.

Where two manufacturers publish figures for the same fuse (Mini: Littelfuse and Bussmann; glass: Bussmann and Littelfuse), the two are averaged. All figures and their sources are in [datasheet-data.md](datasheet-data.md).

## Limits

- These are typical datasheet figures. A given fuse can differ, and other brands are not included.
- Above the fuse's rating there is no datasheet data. The page warns that the estimate is a guess there, and that the fuse is overloaded.
- A few glass fuse sizes (7.5, 12, 14, 35 and 40 A) have no full-load figure, so their estimates don't allow for heating and may read high at heavy loads.
- Let the reading settle before you note it: the fuse takes a little while to warm up.
- Readings this small are sensitive to meter resolution and probe contact.

## Files

- `index.html` is the whole app: one page, no build step.
- `datasheet-data.md` holds the datasheet figures and sources.

## License

MIT, see [LICENSE](LICENSE).
