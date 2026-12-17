<div align="center">

# Cyclone

**A bike computer for any Android phone.**<br>
Big numbers, offline maps, turn-by-turn, climbs, ANT+ and Bluetooth sensors, and rides you can send to Strava.

[![Latest beta](https://img.shields.io/github/v/release/zakusworo/cyclone-beta?label=latest%20beta&color=0e7490)](https://github.com/zakusworo/cyclone-beta/releases/latest)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white)](#get-started)
[![Downloads](https://img.shields.io/github/downloads/zakusworo/cyclone-beta/total?color=db2777)](https://github.com/zakusworo/cyclone-beta/releases)

### ⬇ [Download Cyclone](https://github.com/zakusworo/cyclone-beta/releases/latest/download/cyclone.apk)

Free beta · no account · no ads · about 3 MB

<img src="docs/img/ride-day.jpg" width="200" alt="Ride screen in day colours: turn arrow, speed, timer, distance, averages and sensor values on white">&nbsp;
<img src="docs/img/ride-night.jpg" width="200" alt="The same ride screen in night colours, white on black">&nbsp;
<img src="docs/img/home-day.jpg" width="200" alt="Home screen with clock, a big Ride card and tiles for routes, workouts, history, stats, gear, sensors, options and online">&nbsp;
<img src="docs/img/insights-top-day.jpg" width="200" alt="Ride insights after a ride: a short story of the ride, a new 5 km best, power bests, the longest ride and how it compares with similar rides">

</div>

## What's new in 0.21.2 "Lorne"

- **Fixed: climbing read far too low on slow climbs** on phones without a barometer (found after a rider reported 160 m on a ride from 696 m up to 1007 m). Metres climbed are no longer lost when you slow down or stop.
- **Pushing the bike uphill counts too:** on those phones altitude and climbing now follow you from about 3 km/h.

From 0.21.1 "Mayoral":

- **Climbing while you ride is closer to the final figure** on phones without a barometer (one 75 km ride read 1149 m live and 485 m after the upload; GPS height is now smoothed over a minute). The share card also shows the final figure.
- **Cleaner ride files** after terrain heights, a filled GPS gap or estimated power are added.
- **Problem reports** no longer go out empty when you tap *Send* twice.
- **Google Maps links** planned for a motorbike or car now say that Cyclone's bike route can use different roads.

From 0.21.0 "Emily":

- **GPS lost? The ride keeps going.** When GPS is back, the way in between is filled in (along your route, by road, or a straight line), so distance and the saved track stay whole.
- **"Ride is paused" alarm** when you ride on with the ride paused.
- **Intervals.icu workouts** keep heart rate (bpm) and cadence targets, cool-downs that go down, and the coach's notes (spoken with the voice on).
- **Fixed:** one tap on Start could pause the ride straight away, so nothing was recorded.

<p>
<img src="docs/img/gps-back.jpg" width="230" alt="Ride screen after a GPS gap: the banner says GPS BACK · +0.9 KM (ROUTE), and the distance carries on as if GPS had never gone">&nbsp;
<img src="docs/img/workout-ride-day.jpg" width="230" alt="Ride screen during an Intervals.icu workout: step 1 of 8, the coach's note Easy spin, relax your shoulders, the time left, the heart-rate target 100–106 bpm and the next step">&nbsp;
<img src="docs/img/workout-ride-night.jpg" width="230" alt="The same workout in night colours">
</p>

From 0.20.0 "Ponsonby":

- **Estimated power in uploads:** no power meter? *Ride options → After a ride → Add estimated power to uploads* (off by default) sends Cyclone's estimate to Strava and Intervals.icu. Your ride on the phone keeps sensor data only.
- **Fixed:** new maps show under *On this phone* straight away; a second map download no longer waits forever; the live segment colour clears when you leave a segment.

From 0.19.1 "Symonds":

- **Fixed:** offline map stuck at *0 / 0 MB · waiting to start*. It now says when it waits for Wi-Fi (*Use mobile data now*), and *Download in Cyclone instead* gets the map when the phone's downloader will not.
- **City maps** for Indonesia, 8–155 MB instead of a whole island: Bandung, Jakarta, Surabaya, Semarang, Yogyakarta, Solo, Malang, Bali, Palembang. *Find maps for my location* puts your city first.

From 0.19.0 "Khyber Pass":

- **Segments:** keep any stretch of a ride (a climb, your fastest 5 km…) and every ride over it is timed and ranked; *History → Segments*.
- **Live segments:** *SEGMENT AHEAD*, then your time and gap to your record on the ride screen, and *RECORD!* at the finish.
- **No power meter? Estimated power**, live (*POWER W EST*) and in the summary, always marked as estimated.
- **Watches that hide their heart rate:** *Sensors → Pair → Show all Bluetooth devices*, tap to check, then pair.
- **Delete a ride** (long-press twice in History), **share card with up to 9 numbers**, **fresh insight wordings**, **clear glass Home**.
- **Fixed:** offline map downloads on IPv6-only networks (mirror + automatic retry + *Try again*), and *LOCATION OFF* instead of *NEEDS OPEN SKY*.

From 0.18.0 "Vulcan":

- **Cyclone on your watch: [Cyclone-Wearable](https://github.com/zakusworo/cyclone-wearable)** for Wear OS watches (Galaxy Watch4 and newer, Pixel Watch, TicWatch…). Records rides on the watch alone (GPS, wrist heart rate, climbing) with an offline map, elevation, stops ahead, turn cues and eat/drink reminders. Same version as this app.
- **Watch ↔ phone:** open *History* near the watch and its rides come in by Bluetooth (then *Strava (web)* as usual); picking a route sends the course, stops and turns to the watch. Works while the watch stays paired with another phone.
- **Watch as heart-rate sensor** for any phone: fixed `--` after the watch changed its Bluetooth address.
- **Brighter ride screen:** full brightness while riding (*Ride options → Bright screen while riding*, on by default); battery saver no longer dims to 12 %.
- **Home fits every screen:** on short phones or with large text it scales down instead of scrolling.
- **Map page fields:** *Ride options → Map page fields*, up to 4 numbers above the map.

<p>
<img src="docs/img/watch-ride.png" width="180" alt="Cyclone-Wearable ride page on a round watch: clock, GPS status, timer, speed, distance and heart rate inside a heart-rate ring">&nbsp;
<img src="docs/img/watch-map.png" width="180" alt="Cyclone-Wearable map page: offline map with the course in pink and stops as coloured dots, speed and distance below">&nbsp;
<img src="docs/img/watch-ahead.png" width="180" alt="Cyclone-Wearable Ahead page: next mosque, medical, minimarket, fuel and toilet with distances, and the distance to the finish">
</p>

From 0.17.0 "Nuffield":

- **Share card:** after a ride, Summary → *Share card (picture)*. Your route, distance and up to six numbers on your own photo, contour lines, day, night or a clear sticker; Story 9:16, Post 4:5 or Square; share to WhatsApp or save it.
- **Make it yours:** pick the line colour, write your own title, and drag or pinch the route to move and resize it. The first and last 500 m stay hidden, and only the route's shape is drawn, never a map.
- **Import FIT routes:** Routes → *Import file* (or *Open with* / *Share*) now takes FIT courses from Garmin Connect, Komoot, RideWithGPS or Strava, and recorded rides.
- **Accent colours** (Options → Colours) and a **home wallpaper**: patterns, 12 built-in photos or your own, framed to your screen.

<p>
<img src="docs/img/share-card.jpg" width="280" alt="A share card in Post 4:5: a rider on a white bike at golden hour, the title Golden hour loop, the route drawn in orange over the hills, an orange elevation profile, 34.01 km and moving time, climbing and energy">&nbsp;
<img src="docs/img/share-card-editor.jpg" width="230" alt="The share card screen: the live preview, a note to drag the route and pinch to resize it, and buttons for Look, Shape, Line colour, Title and Choose a photo">
</p>

<sub>Card photo: Abigail Keenan, <a href="https://commons.wikimedia.org/wiki/File:Alpine,_United_States_(Unsplash_8jqna7aA-vs).jpg">CC0 via Wikimedia Commons</a>.</sub>

From 0.16.0 "Quay":

- **Choose your data fields:** Options → *Data page fields*. Tick what the data page shows under the speed dial and put them in order with ▲ ▼. 19 to choose from, new: speed, total time, descent, gradient, VAM, climbing left, lap and clock.
- **↺ Default fields** brings back the original 11 in one tap.
- **Fixed: altitude spikes and too much climbing** on phones without a barometer. GPS height drifts while you stand still, and each stop showed as a spike. Cyclone now holds the height while stopped and, after the ride, uses smoothed terrain heights (like Strava). Older rides are fixed the next time you open them online; their climbing will change, usually down.
- Small tuning of the ride detection thresholds.
- Also in 0.15.4: stops along long routes, long KML imports, sharing from older Google Maps.

<p>
<img src="docs/img/ahead-stops.jpg" width="230" alt="Ahead page: Stops ahead, the next stop of each kind, and below it All stops to the finish, every stop in order with its distance">&nbsp;
<img src="docs/img/gear-tyre.jpg" width="230" alt="Size on the tyre: 26x1.50 typed in, and below it 26 × 1.50 = 2010 mm, measured, from Garmin's wheel-size table">&nbsp;
<img src="docs/img/gear-brand.jpg" width="230" alt="Brand list starting with Generic (no brand) and Not listed? Type your own brand…, then Bianchi, BMC, Brompton">
</p>

From 0.15.2 "Jervois":

- **Fixed: stops ahead missing on some routes**, including ones made in Google Maps. They come back at the next sync.
- **Fixed: an empty GPX no longer replaces your route.** A file with no points is refused, and your route stays.
- **Faster sync for a new route:** stops first, weather warnings after, and a busy server is left sooner.

From 0.15.1 "Britomart":

- **Faster GPS start.** When the last fix is old, Cyclone asks for fresh GPS time and orbit data, so a first fix under open sky takes seconds on most phones.
- **Why GPS is slow, on screen.** No fix after 90 seconds? The ride screen says whether the phone hears no satellites at all (go under open sky) or is still searching.
- **GPS log in problem reports**, so GPS trouble can be looked into.

From 0.15.0 "O'Connell":

- **Ride insights.** Every ride summary now starts with a few friendly sentences on how the ride went: new personal bests, how it compares with your other rides, pacing, wind and heat at the time, effort and recovery (with a heart-rate sensor or power meter), climbs and stops. All worked out on your phone, no account or AI service needed.
- **Fixed: thousands of metres of climbing** on some rides without altitude, after a GPS jump. Affected rides fix themselves the next time they are opened.

<p>
<img src="docs/img/insights-day.jpg" width="230" alt="Ride summary with the new Insights card: Endurance, Flat, 38 km; a short story of the ride and notes on a new 5 km best, power bests, the longest ride, the comparison with similar rides, heart-rate zones, pacing and the main climb">&nbsp;
<img src="docs/img/insights-night.jpg" width="230" alt="The same Insights card in night colours">
</p>

From 0.14.6:

- **Fixed: weather forecast not updating** after syncing rides recorded without altitude. The forecast now updates first, and Cyclone waits out the weather service's per-minute limit instead of giving up.
- **Fixed: Bluetooth sensors not found on Android 8 to 11 with Location off.** The pairing window now asks you to turn Location on.

From 0.14.5:

- **Fixed: stops along the route never appeared on Android 8 and 9.** Their map server now only accepts a newer kind of secure connection; Cyclone asks other servers that still accept these phones.
- **Fixed: "Finish" at the start of out-and-back routes.** On a route that comes back along the same road, you now stay on the way out until you have turned around.

From 0.14.4:

- **Fixed: button labels cut short.** On Android 8 the green button showed only ► instead of ► START or ► RESUME, and the pause button lost its word after switching day/night colours. Labels now always show in full.

From 0.14.3:

- **Fixed: ride numbers cut in half on some phones**, on smaller screens or with the phone's font size or display size turned up (the red button also read "HOLD TO"). Numbers, labels and buttons now fit every screen size and font size, from small phones to tablets, and the home screen scrolls instead of squashing its tiles.

From 0.14.2:

- **Fixed: Cyclone closed every time you pressed Start** on some phones, when Android would not create Cyclone's storage folder. Rides now go to Cyclone's own storage when that happens, and History shows them as usual.

From 0.14.1:

- **Day and night colours.** Black on white for riding in the sun, white on black after dark. **Auto** switches at sunrise and sunset where you are.
- **Distance without a speed sensor is right now.** Cyclone follows your GPS track instead of adding up the phone's speed, which read about 10 % short. Next to a Coros Nomad: 7.30 km against 7.55 km (the Coros started a little earlier).
- **Speed like Strava.** GPS jumps are filtered out, and speed is worked out the same way Strava draws it, so the numbers match afterwards.
- **No more 0 m elevation on Strava** for phones without a barometer: Cyclone adds the altitude from terrain data before the ride goes out.

All versions: [CHANGELOG.md](CHANGELOG.md)

## Get started

1. **Download** [`cyclone.apk`](https://github.com/zakusworo/cyclone-beta/releases/latest/download/cyclone.apk) on the phone, wait until it has finished, and open it. Android asks once to allow installing apps from your browser.
2. **Open Cyclone** and allow location (and **Nearby devices** if you use Bluetooth sensors).
3. **Get the map for your area:** Options → Offline maps → **Find maps for my location**. Pick the smallest map that covers where you ride; Wi-Fi recommended.
4. **Keep the recording steady:** Options → This phone → turn battery optimisation **off** for Cyclone. Otherwise Android may thin out the recording while the screen is off.
5. **Ride:** tap the big **Ride** card, then **► Start** (or press Vol+).

Already have Cyclone? You don't need to download again: the app tells you when a new version is out.

<details>
<summary><b>"There was a problem parsing the package"</b></summary>

The download is incomplete. Delete it and download again, on Wi-Fi if you can. On the [Releases](https://github.com/zakusworo/cyclone-beta/releases/latest) page, take `cyclone.apk`, not "Source code".
</details>

## What it does

| Feature | What you get |
|---|---|
| 🚴 **Ride screen** | Speed, time, distance, averages, heart rate, cadence, power, altitude, calories. Four pages (data, map, climb, ahead) switched with a button or the volume keys, so it works with gloves. The numbers size themselves to fit the screen, from small phones to tablets. |
| 🌗 **Day and night** | Black on white in the sun, white on black after dark. Auto by sunrise and sunset, or pick one in Options. Tap the clock on the ride screen to change it while riding. |
| 🗺️ **Maps and routes** | Offline maps for your area. Routes from Google Maps (share the link to Cyclone), GPX, FIT, KML or KMZ. Turn-by-turn with street names, an off-course alarm, and the way back worked out offline. |
| ⛰️ **Climbs** | The climb profile coloured by gradient, the next climb on your route, and metres left to the top. Without a route, the climb you are on. |
| 📡 **Sensors** | Bluetooth heart rate, speed, cadence and power on any phone. ANT+ too on phones that have it (many Samsungs). Each bike keeps its own tyre size and sensors. |
| 🏋️ **Training** | Heart rate and power zones, structured workouts (.zwo files or from Intervals.icu), auto-lap, eat and drink reminders, spoken cues. |
| 🌦️ **Ahead** | Weather along your route, BMKG weather warnings (Indonesia) and stops ahead: water, minimarkets, fuel, toilets, mosques, bike shops, medical help. |
| 📊 **After the ride** | Insights in plain words (bests, pacing, wind, effort and recovery), a summary with charts, climbs and best efforts; history, personal records, weekly goals and streaks. Rides are saved as .fit files for Strava, Intervals.icu, Garmin Connect or Komoot. |
| 🆘 **Safety** | Crash detection: after a hard fall and no movement, a message with your location goes to your contact (via ntfy or Telegram) unless you press I'M OK. |

<details>
<summary><b>More screenshots</b></summary>
<br>

| Map | Climb | Ahead |
|:---:|:---:|:---:|
| <img src="docs/img/map-day.jpg" width="230" alt="Map page: offline map with the route in pink, your position and the next turn"> | <img src="docs/img/climb-day.jpg" width="230" alt="Climb page: altitude, grade, VAM, the next climb and a profile coloured by gradient"> | <img src="docs/img/ahead-day.jpg" width="230" alt="Ahead page: temperature, rain, wind, BMKG warnings, the weather along the route and the next stops"> |
| <img src="docs/img/map-night.jpg" width="230" alt="Map page in night colours"> | <img src="docs/img/climb-night.jpg" width="230" alt="Climb page in night colours"> | <img src="docs/img/ahead-night.jpg" width="230" alt="Ahead page in night colours"> |

<img src="docs/img/home-night.jpg" width="230" alt="Home screen in night colours">&nbsp;
<img src="docs/img/insights-top-night.jpg" width="230" alt="Ride insights in night colours">

</details>

How to use every screen: **[TUTORIAL.md](TUTORIAL.md)**

## Questions

<details>
<summary><b>How do I get my rides on Strava?</b></summary>

After a ride, tap **Strava (web)** on the summary (or in Online → your rides). Cyclone saves the ride into **Download/Cyclone** and opens Strava's upload page in your browser: tap **Choose Files** and pick it. Strava's own app can't upload files, which is why this goes through the browser.

**Intervals.icu** uploads by itself: paste your free API key and athlete ID in Online. If you have your own Strava API app, Online can upload to Strava by itself too.
</details>

<details>
<summary><b>Why is my distance different from my watch or bike computer?</b></summary>

A phone's GPS is not as good as a dedicated unit's, and every device smooths its track in its own way, so a difference of 2–3 % is normal. Before 0.14.1 Cyclone read about 10 % short without a speed sensor; that is fixed. For the most exact distance, pair a wheel speed sensor and set your tyre size in Gear.
</details>

<details>
<summary><b>Why did Strava show 0 m elevation?</b></summary>

Phones without a barometer (an air-pressure sensor) measure height with GPS, and some phones give no usable height at all. From 0.14.1, a ride recorded without altitude gets it from terrain data (Open-Meteo) as soon as the phone is online, before it goes to Strava. The ride summary shows where the altitude came from.
</details>

<details>
<summary><b>Does it need internet?</b></summary>

No, not while riding: GPS works without mobile data, and with the offline map and routing data for your area (downloaded once, on Wi-Fi) maps, routes and the way back all work offline. Weather, warnings, stops and uploads update whenever the phone is online.
</details>

<details>
<summary><b>How much battery does it use?</b></summary>

On a test ride a Poco X3 used about 5 % in 80 minutes with the screen on. For long days, turn on **Options → Ride options → Battery saver while riding** (dimmer screen that may turn off, GPS every 2 seconds) and bring a power bank.
</details>

<details>
<summary><b>Can I read it in bright sun?</b></summary>

Yes: the day colours (black on white) are made for that, and Auto switches to them at sunrise. Turn the phone's brightness up too; Cyclone keeps the screen on while you ride.
</details>

<details>
<summary><b>What happens to my data?</b></summary>

Rides stay on your phone. Nothing is uploaded unless you connect Strava or Intervals.icu, press Strava (web), send a problem report, or a crash alert goes to your contact. Weather, warnings, stops and terrain heights come from free public services (Open-Meteo, BMKG, OpenStreetMap), which get the route or your position to answer. No account, no ads, no tracking.
</details>

<details>
<summary><b>Which phones work?</b></summary>

Any phone with Android 8.0 or newer and GPS, small or large: the ride numbers size themselves to fit the screen, and Cyclone follows the phone's font size setting up to 1.3 times the normal size. A phone with a barometer gives the smoothest altitude. ANT+ sensors need a phone with ANT+; Bluetooth sensors work on any phone.
</details>

## Updates

Cyclone checks for a new beta twice a day and shows a notification when one is out. Tap it to download and install (Android asks you to confirm). You can also check in **Options → Beta & updates**. Your rides and settings are kept.

## Found a problem?

**Cyclone closed by itself or froze?** Go to **Options → Beta & updates → Send problem report**, or tap the "Cyclone closed unexpectedly" notification. Your e-mail app opens addressed to Cyclone support (cyclonebikeco@gmail.com) with the report attached; press Send. The report holds Cyclone's own log, the phone model, the app version and the active route's name, not your rides.

For anything else, open an [issue](https://github.com/zakusworo/cyclone-beta/issues/new). Say what you did, what happened and what you expected. **Options → Beta & updates → Copy phone details** gives the app version, phone model and Android version to paste in. A ride's .fit file helps a lot: open the ride in History, tap **Strava (web)**, and attach the copy it saves in Download/Cyclone.

---

This repository hands out the beta builds; the app's source code is not here.<br>
Maps: © OpenStreetMap contributors, built by the [Mapsforge](https://github.com/mapsforge/mapsforge) project. Bike routing: the [BRouter](https://github.com/abrensch/brouter) engine (MIT licence) with routing data from brouter.de. Weather and terrain heights: [Open-Meteo](https://open-meteo.com). Weather warnings: BMKG.
