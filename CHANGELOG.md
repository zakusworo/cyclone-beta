# Changelog

All beta releases of Cyclone. Download them from [Releases](https://github.com/zakusworo/cyclone-beta/releases);
the app also offers each new version as a notification.

Version numbers are **major.minor.patch**: the last number goes up for very small changes and fixes, the
middle one for small updates, the first one for major updates.

## 0.21.2 · 2026-12-17 · Lorne

Climbing during the ride no longer reads far too low on slow climbs.

**Fixed**
- **Climbing read far too low on phones without a barometer.** Every time you slowed below 5.4 km/h, metres already climbed but not yet counted were thrown away. A slow climb with a few stops could lose half of its climbing or more. Those metres are now kept. Found after a rider reported 160 m on a ride from 696 m up to 1007 m. Phones with a barometer are not affected.
- **Pushing the bike uphill now counts.** On phones without a barometer the altitude stood still below 5.4 km/h; it now follows you from about 3 km/h.

## 0.21.1 · 2026-12-14 · Mayoral

Climbing during the ride now matches the upload, cleaner ride files and problem reports that no longer go missing.

**Fixed**
- **Climbing read far too high on phones without a barometer.** GPS height wanders by 10 m or more even on flat road: one 75 km ride showed 1149 m climbed during the ride and 485 m after the upload. Cyclone now counts climbing from GPS height smoothed over a minute, so the number you see while riding is much closer to the final one. Phones with a barometer are not affected.
- **The share card shows the final climbing figure.** When you are online it adds the terrain heights first (as the ride summary and *Strava (web)* already did), so the card and the upload agree.
- Ride files that got terrain heights, a filled GPS gap or estimated power could carry the old GPS height as a second value in the altitude and speed fields. They are now written cleanly.
- **Problem reports:** if you tapped *Send* twice (for example after closing the share sheet), the second report came out empty. Every report now includes the problems from the last 3 days again, so nothing is lost.

**Changed**
- Routes from a Google Maps link planned for a motorbike or car: Cyclone now says that its bike route can use different roads than Google's. To keep a road, drag the route onto it in Google Maps and share the link again.

## 0.21.0 · 2026-12-04 · Emily

Safer recording, a GPS-loss failsafe and full Intervals.icu workout targets.

**New**
- **GPS lost mid-ride? The ride keeps going.** The timer keeps running (and a wheel sensor keeps the distance). When GPS comes back, Cyclone works out the way you rode in between: along your route if you follow one, else by road with the built-in router on the offline routing data, else a straight line with a detour allowance. The distance is added straight away, and the saved ride gets positions across the gap, so Strava draws one continuous ride.
- **"Ride is paused" alarm:** paused by hand but riding (over 9 km/h for 20 s)? Cyclone sounds an alarm, vibrates, says "Ride is paused" (with the voice on) and wakes the screen, every minute until you resume.
- **Workouts from Intervals.icu keep every target:** heart rate targets in bpm (ramps go the right way, so a cool-down goes down), cadence targets, and the coach's notes for each step (spoken with the voice on). Heart rate, power and cadence held off target are called out (*Options → zone alerts*).
- **.zwo workouts:** cadence targets and text notes are read; a cool-down always goes down.
- No GPS and no wheel sensor, and the phone has not moved for a minute: the ride auto-pauses (it resumes when you move).

**Fixed**
- One tap on Start could count twice and pause the ride in the same second, so it recorded nothing. A second Start/Pause within 1.5 s is now ignored.

## 0.20.0 · 2026-11-26 · Ponsonby

Estimated power for Strava and Intervals.icu, plus fixes.

**New**
- **Estimated power in uploads** (for rides without a power meter): *Ride options → After a ride → Add estimated power to uploads* (off by default). The file sent to Strava or Intervals.icu gets watts worked out from speed, gradient, your weight and the wind (±15–25 %). The ride on your phone keeps sensor data only. Strava and Intervals.icu show these watts like a power meter's, so Cyclone adds "Power estimated by Cyclone" to the description where it can; with *Strava (web)* the file is named `…-estpower.fit` and you add the note yourself. Rides averaging over 35 km/h get none.

**Fixed**
- Offline maps: a map downloaded with *Download in Cyclone instead* now shows under *On this phone* straight away, and city maps show their name (not `bandung-city`) on first open.
- Offline maps: a second map started while the first was finishing could wait forever; Android's daily limit for background downloads now keeps the part already downloaded and says *Try again*.
- Live segments: the green/yellow colour no longer stays after you leave a segment.

## 0.19.1 · 2026-11-23 · Symonds

Incident fix for offline maps.

**Fixed**
- **Map download stuck at "0 / 0 MB · waiting to start".** On mobile data or a hotspot, Android holds a Wi-Fi-only
  download without saying so. *Offline maps* now says it is waiting for Wi-Fi and offers *Use mobile data now*.
- **Downloads Android never starts or stops halfway** (Data Saver, battery managers): *Download in Cyclone instead*
  downloads the map inside Cyclone, resumes after drops and checks the file. If the phone's downloader is switched
  off, Cyclone downloads by itself.

**New**
- **City maps** for Indonesia, 8–155 MB instead of a whole island (Java is 918 MB): Bandung, Jakarta (Jabodetabek),
  Surabaya, Semarang, Yogyakarta, Solo, Malang, Bali, Palembang. *Find maps for my location* puts your city first.
  © OpenStreetMap contributors (ODbL), hosted at [cyclone-maps](https://github.com/zakusworo/cyclone-maps).

## 0.19.0 · 2026-11-22 · Khyber Pass

**New**
- **Segments.** Summary → *Make a segment from this ride* (or the 5 / 10 / 20 km buttons under Best efforts): pick a
  climb, your fastest stretch or any part, check its figures, name it. Every ride that passes it in the same direction,
  past rides too, is timed and ranked (record, 2nd, 3rd as of that day). *History → Segments* lists them with the
  record, time per pass and the fastest passes.
- **Live segments.** On the ride screen: *SEGMENT AHEAD* near a start, a beep and buzz at the start, then your time and
  the gap to your record (green ahead, yellow behind), and the result at the finish (*RECORD!*).
- **Estimated power.** Without a power meter, power is worked out from speed, gradient, your weight and the wind:
  live in the power field (*POWER W EST*) and in the summary (average, zones, best efforts, FTP estimate), always
  marked as estimated. It is never written to the .fit or uploaded.
- **Watches that hide their heart rate:** *Sensors → Pair → Show all Bluetooth devices* lists every device, labelled
  (watch, heart-rate sensor…); tap one to check it has heart rate before pairing. New note on where heart rate can come from.
- **Delete a ride:** in *History*, long-press a ride twice.
- **Share card:** up to 9 numbers; new: elapsed, descent, max heart rate, normalized and max power, temperature,
  wind, personal bests.
- **Ride insights** use new wordings ride after ride, and compare the calories with 11 foods.
- **Home:** clear glass cards, so the wallpaper or the routeprint shows through.
- **Summary track** is dashed where the GPS signal was lost, with tips to keep it.

**Fixed**
- Offline map downloads failed at once on IPv6-only networks (download.mapsforge.org has no IPv6): Cyclone now uses a
  mirror when needed, retries once on the other server, and keeps a failed download listed with *Try again*. With no
  map yet, *Offline maps* finds yours straight away and marks the recommended one.
- Location switched off showed *NEEDS OPEN SKY*: it now says *LOCATION OFF · TURN ON IN SETTINGS*.
- Sync could hold up the app for half a minute; the forecast log said "0 points" when it had skipped.
- Sharing a problem report on Android 17.

## 0.18.0 · 2026-11-21 · Vulcan

**New**
- **Cyclone-Wearable**, Cyclone for Wear OS watches (Galaxy Watch4 and newer, Pixel Watch, TicWatch…), same version
  as this app: rides on the watch alone (GPS, wrist heart rate, barometer, .fit), offline map, elevation, stops ahead,
  turn cues, off-course / climb / eat / drink alerts, heart-rate strap mode. Install guide:
  https://github.com/zakusworo/cyclone-wearable
- **Watch ↔ phone over Bluetooth:** History pulls the watch's rides in (CRC-checked, `…_watch.fit`), then Strava (web)
  and Intervals.icu as usual; choosing a route sends the course, profile, climbs, turns and stops to the watch. Works
  while the watch stays paired with another phone.
- **Map page fields:** Ride options → Map page fields, up to 4 numbers above the map (any data-page field).
- **Bright screen while riding** (Ride options, on by default): full brightness on the ride screen during a ride.

**Fixed**
- Ride screen dim or near black: battery saver forced 12 % brightness. It now only lets the screen time out.
- Home needed scrolling on short phones or with large text: it now scales down to fit.
- Watch heart rate stuck at `--`: Cyclone follows a sensor whose Bluetooth address changes.

## 0.17.0 · 2026-11-19 · Nuffield

**New**
- **Share card.** After a ride: Summary → *Share card (picture)*. A picture of the ride for WhatsApp, a story or a
  post: the route, the distance, up to six numbers you pick and the elevation profile. Put it on your own photo
  (drag to move it), on contour lines, plain day or night, or as a clear sticker (PNG) for your own story photo.
  Story 9:16, Post 4:5 or Square. Share, WhatsApp or save it to the phone.
  - **Line colour:** the route and the profile in Auto or one of nine colours.
  - **Title:** write your own name for the ride instead of *Morning Ride*; Automatic brings it back.
  - **Move and resize the route:** drag the route to move it, pinch (or Smaller / Bigger) to resize it, so it
    sits where your photo has room. Reset puts it back.
  - The first and last 500 m are hidden by default, so where you live or work stays off the picture. Only the
    shape of the route is drawn, never a map or coordinates.
- **Import FIT routes.** Routes → *Import file* (or *Open with* / *Share* from another app) now takes FIT files
  too: courses exported from Garmin Connect, Komoot, RideWithGPS or Strava, and recorded rides. A course keeps
  its own name.
- **Accent colours.** Options → Colours: Cyan (as before), Orange, Green, Pink, Violet or Amber for buttons,
  titles and the route. Speed always stays cyan.
- **Home wallpaper.** Options → Colours → *Home wallpaper*: patterns drawn in your accent (Routeprint, Contours,
  Mountains, Plain), 12 built-in photos (all public domain, from Wikimedia Commons), or your own photo. Move and
  zoom the photo behind a frame of your screen's shape, then Save. The ride screen stays plain.

**Fixed**
- Home: the dock shortcuts no longer show black squares over a wallpaper.

## 0.16.0 · 2026-11-17 · Quay

**New**
- **Choose your data fields.** Options → *Data page fields*: tick the numbers the data page shows under the speed
  dial and put them in order with ▲ ▼, two per row. 19 to choose from; new are speed, total time, descent,
  gradient, VAM, climbing left on the route, lap and clock. Fewer fields means bigger numbers (up to 14).
  **↺ Default fields**, at the top and the bottom of that screen, brings back the original 11.

**Fixed**
- **Altitude spikes and too much climbing on phones without a barometer.** GPS height drifts 10–20 m while you
  stand still, and the elevation chart (over distance) drew each stop as a spike; the drift also counted as climbing.
  Cyclone now holds the height while you are stopped and limits how fast GPS height may change. After the ride,
  when online, GPS height is replaced by terrain heights averaged over about 200 m of road, as Strava does for
  phones without a barometer. Rides already recorded are fixed the next time you open them online, and rides that
  already had terrain heights are redone smoothed: their climbing changes, usually down (a 34 km loop: 226 → 168 m).
- Small tuning of the ride detection thresholds (GPS filtering, crash detection, auto-pause, climbs).

## 0.15.4 · 2026-11-15 · Waterloo

**Fixed**
- **Sharing from older Google Maps works.** A route shared from an older Maps version (like the one on
  Android 6 phones) failed with *Could not import the link: Unknown protocol: intent*. Newer Maps were not
  affected. On older Maps, Share is under **⋮** at the top right, as *Share directions*.
- **Stops along long routes.** On a long course only the first part got its stops: busy servers made each sync
  give up after a piece or two, and an overloaded server that answered "nothing here" was believed. Cyclone now
  downloads the route in pieces, two at a time, asks again when an empty answer looks wrong, and comes back after
  3 minutes instead of half an hour until every piece is in. Bentang Jawa (1,442 km): all 1,084 stops in one go,
  in 4 to 8 minutes.
- **While stops are still downloading**, the Ahead page and the Online screen say *so far, still downloading*,
  and the stops already found show straight away.
- **Long KML and Google Maps routes** no longer close Cyclone while importing. A long route line,
  like the 75,000 GPS points of Bentang Jawa from Google Earth, ran it out of memory.
- **Every stop to the finish:** distances past 1,000 km line up, long names are cut to fit the line instead of
  wrapping onto the next one, and a stop right at the start is counted.

## 0.15.3 · 2026-11-12 · Tamaki

**New**
- **Every stop to the finish.** Below *Stops ahead* on the Ahead page, a new list shows every stop left on
  your route in order (distance, kind, name), all the way to the finish: scroll down to see what is at km 30.
- **Type the size on your tyre.** The tyre list in Gear (edit a bike → Tyre size) now starts with *Type the size
  on the tyre*: enter it as printed on the side, like `26 x 1.50`, `700x25C`, `650b x 47`, `26 x 1-3/8` or the two
  numbers `40-559`, and Cyclone shows the wheel size as you type. Sizes in Garmin's wheel-size table use Garmin's
  measured value; others are worked out from the size. The wheel field on the Sensors screen takes a size too.
- **Your own brand and model.** Not in the list? The brand and model lists now start with *Not listed? Type your
  own brand…*, and what you type shows at the top as *Use "…"*.
- **More tyre sizes** from Garmin's table, including 26 × 1.50, 26 × 1.75, 26 × 1-3/8, 27 × 1-1/4 and the 650 sizes.

**Fixed**
- **Stops ahead on Android 8 and 9.** On these versions Cyclone could reach only some of the backup stops servers;
  one of them was refused because of a missing security certificate. Cyclone now includes it. (The servers
  themselves were overloaded on 11–12 November, so a download may still need another try.)
- **700 × 30C** was set to 2170 mm; Garmin's table says 2146 mm. Road, gravel, city and touring bikes on
  700 × 30C move to 2146 mm by themselves.
- An unreadable stops file no longer closes the ride screen.
- **Stops download faster when the servers are busy.** Cyclone first asks each stops server whether it has
  room and starts with the quickest; a server that does not answer is given up on sooner.
- **Stops come right after you pick or import a route**, not at the next half-hourly sync.
- **No more double stops**: a shop or clinic mapped twice in OpenStreetMap shows once.
- **Ahead page:** the forecast shows before the first GPS fix (it said "No forecast yet"), and "no BMKG
  warnings" is no longer shown in red.
- **Routes** shows your route straight after an update or restart, and starts its offline routing data.
- The Online screen no longer opens the keyboard.

## 0.15.2 · 2026-11-11 · Jervois

**Fixed**
- **Stops ahead missing on some routes.** When the OpenStreetMap server answered a route's stops search with
  an empty list (it sometimes does when it is busy, without saying so), Cyclone kept that empty list for good and
  never searched again, so the Ahead page kept saying *Stops not downloaded yet* however often you synced. Now
  an empty answer is checked with a second server, kept for 6 hours at most, and **Sync now** always searches
  again. Routes that showed no stops get them at the next sync.
- **An empty GPX no longer replaces your route.** A downloaded GPX can hold only the route's name and
  no points (it happened with a RideWithGPS download). Importing one used to overwrite your route of the same
  name; now Cyclone says the file has no points and keeps your route.

**Better**
- **Faster sync for a new route.** Stops now download before the BMKG weather warnings, and **Sync now** skips
  warnings fetched in the last 10 minutes. A busy stops server is left after 75 seconds instead of being waited
  on for minutes and then asked again, and the Online screen shows which server Cyclone is waiting on.
- **Sync now** no longer starts a second sync while one is running; it tells you what the running one is doing.
- When a search really found no stops along a route, the Ahead and Online screens now say so, instead of
  *not downloaded yet*.

## 0.15.1 · 2026-11-10 · Britomart

**New**
- **Faster GPS start.** When the phone's last GPS fix is more than an hour old, Cyclone now asks Android for
  fresh GPS time and satellite orbit data as GPS starts (at most every 30 minutes, and again while it
  searches if the phone comes online later). With it, a first fix under open sky takes seconds instead of
  minutes on most phones. Phones with a MediaTek chip fetch their own orbit data and take only the time.
- **Why GPS is slow, on screen.** With no fix 90 seconds after GPS starts, the ride screen says either
  *No satellites yet · needs open sky* (the phone hears nothing: indoors, under a roof, or a covered pocket)
  or *GPS searching · N satellites heard* (it hears them and is still working out the position).
- **GPS log in problem reports.** Cyclone keeps a short log of what GPS did: when it started, satellites heard
  while searching, how long the first fix took and how accurate it was. Problem reports (Options → Beta &
  updates → Send problem report) now include it, since some phones hide this from Android's own log.

## 0.15.0 · 2026-11-09 · O'Connell

**New**
- **Ride insights.** The summary of every ride now opens with an **Insights** card: a label for the kind of
  ride (Endurance · Rolling · 38 km), a few sentences on how it went, and up to seven short notes, each with
  a line on what it means. Depending on what you recorded, they cover:
  - new personal bests (fastest 5, 10, 20, 40 and 100 km, best power), longest ride, most climbing;
  - how this ride compares with your earlier rides of a similar distance, and your rides in the last 30 days;
  - pacing: the first half against the second, and why one was slower (more climbing, or the wind);
  - wind and temperature at the time of the ride (Open-Meteo), and how much of the ride was into the wind;
  - with a heart-rate sensor or power meter: time in zones, training load with a recovery tip, and whether
    your heart rate crept up later in the ride;
  - the biggest climb with its climbing speed (VAM), stops, calories and progress towards your goals.
  Everything is worked out on the phone from your own rides: no account and no AI service. Only an
  approximate location (about 1 km) and the ride's date go to Open-Meteo for the weather.

**Fixed**
- **Thousands of metres of climbing on rides without altitude.** On phones that record no altitude, Cyclone
  adds it from terrain data after the ride. One GPS fix far away made it follow a straight line to that spot
  and back, adding the hills in between: one test ride showed 15,000 m on 1.8 km. It now follows the ride's
  own distance, which already leaves such jumps out. Rides filled in by earlier versions are filled in again
  once, by themselves, the next time they are opened or synced.
- **Climbing speed (VAM) in the summary's Climbs list** was too high on phones that write records less
  often than once a second; it now uses the real riding time.

## 0.14.6 · 2026-11-09

**Fixed**
- **Weather forecast not updating after rides without altitude.** Before a ride goes online, Cyclone fills in
  missing heights from terrain data. Several such rides in one sync used up the weather service's per-minute
  limit within seconds, and everything after them failed, the forecast included. The forecast now updates
  first, and Cyclone waits out the per-minute limit (about a minute) instead of giving up.
- **Bluetooth sensors not found on Android 8 to 11 while Location is off.** These Android versions show no
  Bluetooth sensors to apps while the Location switch is off. The pairing window now says so and asks you to
  turn Location on, instead of searching in vain.

## 0.14.5 · 2026-11-08

**Fixed**
- **Stops along the route never appeared on Android 8 and 9** (water, minimarkets, toilets, bike shops on the
  Ahead page). Their map server, overpass-api.de, now only accepts TLS 1.3 connections, which Android has from
  version 10. On older Android, Cyclone now asks public mirrors that still accept these phones, one after
  another until one answers; Android 10 and newer still ask overpass-api.de first.
- **"Finish" at the start of out-and-back routes.** On a route that comes back along the same road, the
  position could be matched to the way home: the turn card said "Finish" and the distance to go read 0.2 km a
  few hundred metres into a 2 km route. You now stay on the way out until you have turned around, also when
  the ride was started away from the route.

## 0.14.4 · 2026-11-06

**Fixed**
- **Button labels cut short.** On Android 8 the green button showed only ► instead of ► START or
  ► RESUME, and on any phone the pause button showed only ❚❚ after switching between day and night
  colours: the word had wrapped onto a hidden second line. Button labels are now sized to fit the button
  in capitals and always show in full.

**Guide**
- New screenshots in the [tutorial](TUTORIAL.md) and on the main page, taken with 0.14.4 in day and night
  colours. The tutorial also covers what changed since 0.14.1: small screens and large text, the home screen
  scrolling, the **RIDE RESUMED** banner, rides kept in internal storage on some phones, and two new
  troubleshooting answers.

## 0.14.3 · 2026-11-06

**Fixed**
- **Ride numbers cut in half on some phones** (reported with a photo by a beta tester). On smaller screens,
  or when the phone's font size or display size is turned up, the numbers on the ride screen showed only
  their top half and the red button read "HOLD TO" without "STOP". Every number and label now takes the
  largest size that fits its box, so they stay whole from small phones to tablets (and grow a little on
  tablets). The ride buttons fit their labels and get a little shorter on short screens, leaving more room
  for the data. Text follows the phone's font size up to 1.3×.
- **Home screen tiles squashed to bare icons** on short screens or with large text. Home now fills the
  screen when there is room and scrolls when there isn't. Tile names shrink to fit instead of being cut off.
- **Text cut off at the bottom** when a long label was shortened with "…": the last line of the Ride card
  on Home and the tile subtitles. They now sit on one line, still shortened with "…" when needed, but no
  longer clipped.

## 0.14.2 · 2026-11-05

**Fixed**
- **Cyclone closed every time you pressed Start** on some phones (reported on a Redmi Note 10 Pro with
  Android 16). Android would not create Cyclone's folder in Android/data, so the ride file could not be
  opened. Cyclone now checks that folder first and, if it isn't usable, keeps rides, routes and maps in its
  own internal storage instead. If a ride file still can't be created, Cyclone shows a message and stays
  ready rather than closing. Rides saved in either place show up in History.

## 0.14.1 · 2026-11-03

**New**
- **Day and night colours for the whole app.** Day is black on white, the easiest to read in direct
  sunlight; Night is the familiar white on black. **Auto** (the default) follows the time of day: it
  switches at sunrise and sunset where you are (06:00 and 18:00 until the phone knows where you are),
  worked out on the phone, no internet needed. Choose in Options → Ride options → Colours, or tap the clock
  on the ride screen while riding (Auto → Day → Night).
- **Smoother speed without a speed sensor**, worked out the same way Strava draws its speed (distance over
  the last 5 seconds), so the speed and max speed in Cyclone match what Strava shows afterwards.

**Fixed**
- **Loop routes showed 0 km to go right after the start** when the route leaves and comes back on the same
  road (and when riding the same loop twice in a day). Cyclone now takes the start, and follows you along
  the route by distance.
- **Distance without a speed sensor was about 10 % short.** It was the GPS speed added up second by second,
  which phones under-read, most of all at low speed. It is now measured along your GPS track (each step
  checked against the speed, so standing still or GPS wobble adds nothing). On a tester's Jakarta ride
  ridden next to a Coros Nomad, the same recording gives 7.32 km instead of 6.69 km (Coros: 7.55 km,
  started ~80 m earlier).
- **Jumps in the track line and the speed.** A GPS position that leaps far away for a second or two (tall
  buildings, trees, flyovers) is now dropped, and the speed can no longer jump faster than a bike can
  speed up or brake. Very vague positions (worse than ±50 m) are left out of the track.
- **Elevation 0 m on Strava** for phones without a barometer whose GPS gives no usable height: such rides
  now get their altitude from terrain data (Open-Meteo, 90 m) as soon as the phone is online, before
  Strava (web), Upload or the automatic sync sends them. Older rides get it too when you open them.
- The ride summary says where the altitude came from (barometer, GPS or terrain data).
- The Online screen no longer says "No SIM in this phone" to everyone; the problem-report text now points
  to Strava (web) for saving a ride's .fit file.

## 0.14.0 · 2026-11-02

**New**
- **Android 8.0 (Oreo) and newer** can now install Cyclone; before, it needed Android 10. On Android 8 and 9
  the Strava (web) button asks once for storage access, to save the ride into the Download folder.
- **Gear**: your bikes, each with a photo. Only the type is needed; brand, model, year, weight, tyre size and
  km ridden before Cyclone are optional. Brands and models come from a list that grows without an app
  update; a bike that is not in it can be typed in and suggested (only brand, model, year and type are sent).
- Each bike keeps its own tyre size (for speed from a wheel sensor) and its own speed and cadence sensors.
  Heart rate and power sensors stay with you. **Ride this bike** switches before a ride; every ride is
  counted for the bike it was ridden on, so each bike shows its own km and rides.
- **Stats & goals**: up to four goals (distance, riding time, climbing or rides, per week, month or year)
  with a progress ring and the pace still needed. This week / month / year against the last, a bar chart,
  weekly streaks, and km per bike. The Stats tile on the home screen shows your first goal.

**Changed**
- 0.13.0 was not released on its own; its Gear and Stats are part of this version.
- The home screen has two more tiles (Stats, Gear); long tile names shrink to fit.
- Your current settings become your first bike automatically, so nothing changes until you open Gear.

## 0.12.1 · 2026-11-02

**Changed**
- One tap to update: **Options → Beta & updates → Check & update** checks for a new version and, if there
  is one, downloads and installs it straight away (Android still asks you to confirm). Before, a second
  tap was needed. This works from the next update after 0.12.1.

## 0.12.0 · 2026-11-02

**New**
- Problem reports. If Cyclone closes unexpectedly (a crash, "not responding", or Android stopping it), it
  notes what happened and shows a notification at the next start.
- **Options → Beta & updates → Send problem report** opens your e-mail app addressed to Cyclone support
  (cyclonebikeco@gmail.com) with the report attached; you press Send. You can send a report without a
  crash too: it carries Cyclone's log.
- Reports hold Cyclone's own log, phone model, app version and the active route's name, not your rides.
  Nothing is sent until you press Send in your e-mail app.
- On Android 11 and newer, a force close from before this update may still be found in Android's records
  and offered for sending.

## 0.11.0 · 2026-11-02

**New**
- Routes from Google Maps. Plan the route in Google Maps (any mode; motorbike works well), tap **Share**
  and pick **Cyclone route**, or copy the link and press **Paste Google Maps link** on Routes. A start and
  a destination are enough; add stops to steer the route along the roads you want. Cyclone draws a bike
  route through your stops, with climbs and turn-by-turn.
- Import KML and KMZ files (Google My Maps, Google Earth) as well as GPX. These keep their exact line.
- Bike routing built in. When you leave your route, the way back now works offline with no extra app.
  Each area's routing data (about 40 MB) downloads by itself on Wi-Fi when you pick a route, or with the
  button on Routes.

**Fixed**
- The speed bar no longer fills up at 40 km/h. It starts at 60 km/h, grows when you go faster, and
  shows its top value.
- Beta & updates says at once when there is no internet instead of waiting for minutes.
- Routes screen buttons no longer cut off their labels.

## 0.10.0 · 2026-11-01

First beta.
- Offline maps: find and download the map for where you are (Options → Offline maps).
- Recording stays at one point per second with the screen off.
- Fastest 5 km / 10 km times fixed.
- Height above sea level corrected on Android 13 and older.
- Rider & zones, auto-pause and sounds are now in Options.
- Beta updates and messages from the developer, checked twice a day.
