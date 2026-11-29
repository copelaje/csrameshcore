# Companion Battery Runtime Test

How long does a MeshCore companion last on a charge? I charged three companions, unplugged them together, and logged battery voltage in Home Assistant until each one died.

---

## Results

![Battery voltage over time for three companions. T1000-E stock dies first on Nov 24, T1000-E with EasySkyMesh dies on Nov 26, Heltec Mesh Node T1 dies on Nov 28. All three curves decline slowly, show a small elbow between 3.8 and 3.9 V, then drop steeply at the end.](assets/battery-test/companion-battery-runtime.webp){ .constrained-image }

| Device | Firmware | Battery | Runtime | vs. stock T1000-E | Avg. current* |
|---|---|---|---|---|---|
| [SenseCAP T1000-E](hardware.md#seeed-sensecap-card-tracker-t1000-e) | Stock MeshCore 1.18.0 | 700 mAh | **3 d 6 h** (78 h) | baseline | ~9.0 mA |
| [SenseCAP T1000-E](hardware.md#seeed-sensecap-card-tracker-t1000-e) | [EasySkyMesh](https://wiki.seeedstudio.com/easyskymesh_t1000e/) power saving 1.18.0 | 700 mAh | **4 d 11 h** (107 h) | +38% | ~6.5 mA |
| [Heltec Mesh Node T1](https://heltec.org/project/mesh-node-t1/) | Stock MeshCore 1.18.0 | 1850 mAh | **6 d 18 h** (162 h) | +108% | ~11.4 mA |

<small>*Rated capacity divided by runtime - a ballpark for comparison, not a measurement.</small>

- **EasySkyMesh added 38% runtime** on identical hardware. It's a community MeshCore build that saves power mainly by letting the radio sleep between short listening windows.
- **The T1 lasted longest because of its battery, not efficiency.** It has 2.6x the capacity but ran only 2.1x as long, and drew the most current of the three.

**Test notes:** all three started at or near full around 12:30 on Nov 21 and sat indoors at about 70°F. A phone was paired over Bluetooth at times, mostly with the EasySkyMesh unit. Home Assistant polled the T1000-Es for telemetry every 5 minutes and the T1 hourly (hence its stair-step line). Each reply is a fraction of a second of transmitting, so polling accounts for well under 1% of the power used.

---

## Reading the Curves

All three are lithium cells, and the shape of the curves comes from the battery chemistry, not MeshCore. Replotting each run against its own charge remaining, instead of the calendar, shows it clearly - the three curves land almost on top of each other:

![Voltage vs. charge remaining for all three companions. The three curves overlap closely: about 4.2 V at full, a gentle slope with an elbow near 3.8 V at half charge, a long flat stretch to about 3.65 V, then a steep cliff in the last 5-8%. A dashed straight line from 4.2 V to 3.0 V shows the battery percentage formula sitting far below the real curve. Shaded bands mark above 3.8 V as more than half, 3.7-3.8 V as half down to about 20%, 3.6-3.7 V as find a charger, and below 3.6 V as charge now.](assets/battery-test/voltage-vs-charge.svg)

**Slow decline, then a cliff.** Almost all the energy comes out between about 4.2 V and 3.65 V. Below that the cell is nearly empty and voltage drops fast, made worse by transmit current spikes as internal resistance rises. The cliff was only the last 5-8% of each run: 4.5 hours on the stock T1000-E, 6 on EasySkyMesh, about 13 on the T1.

**The elbow at 3.8-3.9 V.** Every curve bends here at the same point in its run, just before halfway, no matter how long the run was. That points to the battery itself: the graphite anode shifts between internal structural stages near half charge, which shows up as a small step in cell voltage.

---

## How Accurate Is the Battery Percentage?

Not very. The logged percentage is a straight line from **3.0 V = 0%** to **4.2 V = 100%**, but lithium voltage doesn't fall in a straight line. It's accurate near full and badly optimistic below half:

| Actually left | Reported (T1000-E stock / EasySkyMesh / T1) |
|---|---|
| 75% | 79% / 81% / 78% |
| 50% | 66% / 67% / 68% |
| 25% | 61% / 63% / 62% |
| 5% | 53% / 53% / 49% |

Each device first showed **50% with only 4-5% of its runtime left**, and none reached 0%. The T1 died showing 17%.

Voltage is a far better guide, and all three devices agreed closely. In the [chart above](#reading-the-curves), the gap between the dashed line and the real curves is how far off the percentage is.

!!! tip "Rule of thumb"
    **3.8 V is about half. 3.7 V, find a charger. 3.6 V, charge now.** If your app only shows a percentage, treat 50% as "charge soon".

---

!!! success "Key takeaways"
    - **Power saving firmware is free runtime:** EasySkyMesh took the T1000-E from 78 h to 107 h.
    - **A bigger battery is still the biggest lever:** the T1 ran almost 7 days.
    - **Lithium fades slowly, then collapses:** below about 3.65 V you have hours, not days.
    - **Don't trust the battery %:** go by voltage instead.
