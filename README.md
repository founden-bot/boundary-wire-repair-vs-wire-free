# Boundary Wire Failed: Repair vs Switch to Wire-Free (2027 Open Dataset)

Published under **CC BY 4.0** by [BestRobotMower.co](https://bestrobotmower.co/boundary-wire-failed?utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak).

Built for owners of wired robot mowers (Husqvarna Automower, Worx Landroid, Gardena Sileno, Robomow, Stihl iMOW, Yard Force, Bosch Indego) dealing with a blinking blue/red station light, **"No loop signal"**, or **"Wire missing"** error.

- **Interactive 7-country repair-vs-replace tool with live stocked offers:** [bestrobotmower.co/boundary-wire-failed](https://bestrobotmower.co/boundary-wire-failed?utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)
- **Interactive static viewer (GitHub Pages):** [founden-bot.github.io/boundary-wire-repair-vs-wire-free](https://founden-bot.github.io/boundary-wire-repair-vs-wire-free/)
- **Live open-data feeds:** [CSV](https://bestrobotmower.co/api/dataset/boundary-wire-repair.csv) | [JSON](https://bestrobotmower.co/api/dataset/boundary-wire-repair.json)

## 5-Minute Fault Check Before Spending a Dollar

1. **Inspect base terminals (2 min):** Unplug Left/Right connectors (AL/AR on Husqvarna/Gardena, red/black clips on Worx). Check for green copper corrosion or loose crimps, trim 1 cm fresh copper, and re-seat.
2. **Run the 2-metre short test loop (3 min):** Connect a 2 m scrap wire straight across the dock's Left and Right terminals. Solid green = base is healthy and the break is in the yard. Still blinking blue/red = charging board or power supply failed, not the buried cable.
3. **Swap guide wire G1 (2 min, Husqvarna/Gardena):** Swap AL with G1 to immediately tell which half of the perimeter broke.
4. **Measure loop resistance with a multimeter (2 min):** Healthy 150 to 400 m loop usually reads 2 to 20 ohms. Infinite (OL) = clean break. 30 to 500+ ohms = corroded partial break or waterlogged splice.
5. **Trace and seal properly:** Use an AM radio near 600 kHz static or a $35 to $50 tone tracer (NF-816 class). Seal only with gel-filled crimp connectors (3M Scotchlok 314) or solder plus adhesive heat shrink, never electrical tape.

## Repair vs Switch to Wire-Free Decision Table (2027)

| Scenario | Mower age | Garden profile | 3-yr repair + upkeep (US est.) | Verdict | Recommended navigation |
| --- | --- | --- | --- | --- | --- |
| First known spade/edger cut | 1 to 2 years | Flat, <= 500 m², open sky | $45 DIY / $185 dealer | **Repair now** | Keep existing wire |
| Single break under dense trees | 1 to 3 years | Heavy tree canopy / brick walls | $45 DIY / $185 dealer | **Repair now** | Keep wire (or 3D LiDAR later) |
| 2nd or 3rd break (aerator / frost) | 3 to 5 years | Medium 800 to 1,200 m², open sky | $480 to $765 (repairs + battery) | **Borderline** | RTK + Vision ($769 to $1,199 US) |
| Brittle wire / full loop re-lay needed | 3 to 5 years | Medium 800 to 1,200 m², open sky | $890 to $1,075 (re-lay + battery) | **Replace with wire-free** | RTK + Vision or LiDAR + Vision |
| Mystery intermittent loop fault (high ohms) | 6+ years | Medium to Large, open or mixed shade | $850 to $1,220 (visits + battery/PCB) | **Replace with wire-free** | LiDAR + RTK + Vision or LiDAR + Vision |
| Corroded loop under heavy trees | 5+ years | Up to 1,500 m², heavy tree cover | $950 to $1,430 (re-lay + overhaul) | **Replace with wire-free** | Satellite-free 3D LiDAR + Vision (no RTK pole) |
| Wire breaks + mower slips across boundary on hills | 4+ years | Steep 45% to 80% slope | $765 to $1,430 (re-lay + upkeep) | **Replace with wire-free** | AWD Wire-Free (70% to 80% rated) |
| Front & back yard separated by driveway/patio | 4+ years | Multi-zone across paved path | $950 to $1,650 (saw-cut / re-lay + upkeep) | **Replace with wire-free** | RTK + Vision or 3D LiDAR multi-zone |

## Check Stocked Replacements for Your Exact Garden

- [United States (USD)](https://bestrobotmower.co/boundary-wire-failed?market=us&utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)
- [United Kingdom (GBP)](https://bestrobotmower.co/boundary-wire-failed?market=uk&utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)
- [Australia (AUD)](https://bestrobotmower.co/boundary-wire-failed?market=au&utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)
- [Germany & Austria (EUR)](https://bestrobotmower.co/boundary-wire-failed?market=de&utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)
- [Netherlands & Belgium (EUR)](https://bestrobotmower.co/boundary-wire-failed?market=nl&utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)
- [Canada (CAD)](https://bestrobotmower.co/boundary-wire-failed?market=ca&utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)
- [France (EUR)](https://bestrobotmower.co/boundary-wire-failed?market=fr&utm_source=github-wb&utm_medium=dataset&utm_campaign=wirebreak)

Some of the links on BestRobotMower.co are from our partners. We might earn a commission if you click one.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). Verified 2026-12-31.
