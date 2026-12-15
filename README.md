# Strava Segment Map

A map of 81 Strava segments in Albuquerque that my old Strava account still holds over my current one: 40 where the old account has the faster time, and 41 that my current account has never ridden. I use it to pick which segments to go after next.

**Live map:** https://mechanicalrandolph.github.io/strava-segment-map/

## What you are looking at

- Each colored line is one Strava segment. A green dot marks the start and a checkered dot marks the finish, the same as on Strava.
- The list on the left shows all 81 segments. The first 40 are sorted by the gap between my old time and my current time, smallest gap first. The last 41 are the never-ridden ones, sorted by the speed needed to beat the old time, slowest first.
- Click a row in the list to zoom to that segment. Click a line on the map to see its details.
- Use the checkboxes to show or hide segments. The box next to a color name turns that whole group on or off, and the **Show all** and **Hide all** buttons do everything at once.
- Each segment has a **Strava** link that opens its page on Strava.
- The box in the top right corner switches the background between satellite with street names, satellite only, and a plain street map.

Each segment shows:

| Field | Meaning |
|---|---|
| Gap | How much time I need to cut to beat my old time |
| Old account | My best time on the old account (the time to beat) |
| New account | My best time on the current account |
| Distance | Segment length in miles |

## What the colors mean

The 40 segments where both accounts have a time are sorted by gap and split into 7 groups, colored in rainbow order. Violet is the closest to being beaten. Red is the furthest away.

| Color | Gap to beat | Segments |
|---|---|---|
| Violet | 1 to 8 seconds | 6 |
| Indigo | 9 to 12 seconds | 6 |
| Blue | 13 to 17 seconds | 6 |
| Green | 18 to 28 seconds | 6 |
| Yellow | 34 to 42 seconds | 6 |
| Orange | 50 seconds to 1:06 | 5 |
| Red | 1:20 to 3:56 | 5 |
| Light blue | Never ridden on the current account | 41 |

The light blue segments have no gap, because the current account has no time on them. They show the average speed needed to beat the old account's time instead.

## Where the segments are

Most are on the North Diversion Channel trail and the Osuna / Bear Canyon path. The rest are around UNM and downtown, along the Bosque trail, and on Montaño.

## About the data

- Times were read from Strava on December 14, 2026. They do not update on their own.
- The old account has 135 segments in total. This map shows the 40 where the old account is still faster and the 41 the current account has never ridden. The 35 where the current account is already faster are left off.
- 19 segments could not be compared yet (Strava stopped showing times partway through, and some segments are flagged hazardous), so they are not on the map.
- Segment lines follow the GPS track from my old rides, drawn as smooth curves through those points. Phone GPS can be off by a few yards, so a line may sit slightly to one side of the trail.

## How to run it yourself

There is nothing to install. The whole map is one file.

1. Download `index.html`.
2. Open it in a web browser.
3. Stay connected to the internet, because the background map loads online.

## How to update the times

All the data is in the `SEG` list near the top of the script in `index.html`. Each line is one segment:

```js
["Road bike", 0.47, "2:06", "2:07", "14442,60493;14303,60479;...", 9162054],
```

In order, the values are: segment name, distance in miles, old account time, current account time, the GPS points, and the Strava segment number (the number at the end of the segment's Strava web address). To update a time, change the fourth value. The sorting, the 7 color groups and the list all rebuild themselves when the page loads. If the current time becomes faster than the old time, delete that line.

The never-ridden segments are in a second list right below it, called `NEVER`. Its lines are the same but have no current account time:

```js
["Segment 0", 0.29, "1:12", "12745,60607;12766,60469;...", 10033002],
```

After I ride one of these, delete its line from `NEVER` if I beat the old time. If I rode it but was slower, move it into `SEG` and add my time as the fourth value.

## Files

| File | What it is |
|---|---|
| `index.html` | The map, the segment data and the code, all in one file |
| `README.md` | This page |

## Credits

- Map display: [Leaflet](https://leafletjs.com/)
- Satellite imagery and street names: Esri World Imagery and World Transportation
- Street map: USGS The National Map
- Segment names and times: Strava
