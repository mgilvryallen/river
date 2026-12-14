# River

Any river, lake or creek in the U.S. as moving water, live from the U.S. Geological Survey's gauges. It opens on the Rogue. Leave it open on a shelf and glance at it.

**Use it:** https://mgilvryallen.github.io/river/

- **How full:** the water rises and falls with the river, measured against every past year on today's date. Halfway up the screen is the usual for the date, marked with a dashed line. A record low sits near the bottom, a record flood near the top.
- **How fast:** the current runs faster when the river does, and the surface gets choppier.
- **What colour:** clear green at low water, blue-green around the usual, silty brown as it climbs or rises fast. Cold water leans a little bluer.
- **The past week** is a faint line across the screen, a week ago at the left and now at the right.
- **The words:** today's flow in cubic feet a second, how it compares with the usual for the date (or "lower than any Dec 14 in 87 years of records"), whether it's rising or falling, the water temperature where the gauge measures it, and the time of the reading. Tap the water to hide them.
- **Pick any water:** tap the name. Type a river, lake or creek ("Klamath", "Lake Tahoe") and pick from the gauges reporting right now. A place works too ("Mt Ashland", "Bend, OR") and lists the gauges around it, or tap **near me** for the closest ones. A USGS site number works too. Your picks stay at the top of the list, above the Rogue, Applegate, Illinois and Chetco gauges.
- **Who lives there:** every minute or so a small fish native to that water swims by, mostly upstream: dace, shiners, young trout and salmon in the Rogue, darters and minnows back east. Once in a few minutes something bigger comes past: a chinook or steelhead, a sturgeon, a catfish or gar, or a beaver or otter at the surface (an alligator or manatee in Florida, a seal near the coast). The cast comes from the gauge's watershed and the kind of water (creek, big river, lake, estuary), and its name shows faintly as it crosses. Add `?creatures=often` to the link to see them every few seconds.
- **Lakes** show their level instead of a flow, in feet against the usual for the date, and their water lies still.
- Opens on the Rogue at Grants Pass, then remembers your gauge. Link to one with `mgilvryallen.github.io/river/#site=14359000` (Gold Ray).
- New readings every 15 minutes. Recent readings are provisional and the USGS can revise them.
- **Keep the screen on** (in the gauge list) to leave it out like a picture.

## Put it on your phone

- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, tap the menu, then **Install app**.

It opens offline too, with the last readings it had.

## Make your own copy

Click **Use this template** on GitHub, then **Settings → Pages**, source `main`. Everything is in `index.html`. Change `GAUGES` (the starting list) and `DEFAULT_SITE` for your own river. The data comes from the USGS Water Data APIs (`api.waterdata.usgs.gov`) and needs no key at this rate.

## Adding sound

Everything the picture draws from is in `window.River`, so a sound layer can plug in without touching the drawing:

```js
River.addLayer({
    // A new reading came in (or the gauge changed)
    update(state) { /* state.value, state.kind ('flow' or 'level'), state.still, state.level, state.ratio, state.speed, state.turbidity, state.trend, state.tempC, state.week */ },
    // Every frame, with the eased values the picture is showing right now
    frame(dt, state, motion) { /* motion.level, motion.speed, motion.turbidity: 0..1, ~1, 0..1 */ }
});
```

`level` is 0.5 at the usual flow for the date, `speed` is 1 at the usual and climbs with the flow, `turbidity` runs from clear (0) to muddy (1). Drone's just-intonation engine (`buildEngine()` in the Drone repo) could follow these.

Made by [M'Gilvry Allen](https://mgilvryallen.com).
