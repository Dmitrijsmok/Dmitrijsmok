# Showcase: Smart Charging in nordpool1hprices (video)

A 47-second walkthrough of the Smart Charging feature in my Android app: the car is plugged in at midday, the app holds charging while electricity is expensive and lets it run only in the cheap 15-minute slots of the night.

<a href="media/smart-charging-showcase.mp4"><img src="media/smart-charging-poster-small.jpg" width="300" alt="Smart Charging showcase: charging session paused while the price is above the threshold"></a>

[▶ Watch the video (MP4, 4 MB)](media/smart-charging-showcase.mp4)

## Screens

<table border="0" style="width:100%; border-collapse:collapse; border:0;">
	<tr>
		<td style="width:33%; text-align:center; padding:6px; vertical-align:top;">
			<img src="media/smart-charging-01-prices.jpg" width="240" alt="Home screen: Nord Pool prices and chart" />
			<div style="margin-top:6px; font-weight:600;">Prices &amp; chart</div>
		</td>
		<td style="width:33%; text-align:center; padding:6px; vertical-align:top;">
			<img src="media/smart-charging-02-setup.jpg" width="240" alt="EV Charger screen: Smart Charging with a 0.11 €/kWh threshold" />
			<div style="margin-top:6px; font-weight:600;">Smart Charging: threshold 0.11 €/kWh</div>
		</td>
		<td style="width:33%; text-align:center; padding:6px; vertical-align:top;">
			<img src="media/smart-charging-03-result.jpg" width="240" alt="Session result: 28.4 kWh for 3.07 €, saved 0.20 €" />
			<div style="margin-top:6px; font-weight:600;">Result: 28.4 kWh for 3.07 €, saved 0.20 €</div>
		</td>
	</tr>
</table>

## What the video shows

1. Home screen: hourly and 15-minute Nord Pool prices for Latvia, battery level and real range of the car; the Today & Tomorrow price list is scrolled through.
2. EV Charger screen: Smart Charging is switched on with a price threshold of 0.11 €/kWh.
3. A time-lapse of one night: charging stays paused while the price is above the threshold, and energy, cost and battery level count up only in the cheap slots.
4. Charging History: the finished session with energy, cost, a price chart and how much it saved compared with charging non-stop.

## Data

- Real Latvian 15-minute prices (incl. VAT) from 18.12.2026 12:00 to 19.12.2026 12:00.
- A real charging session from that night: 28.4 kWh, 3.07 €, battery 44% to 89%.
- The 0.11 €/kWh threshold is simulated for the demo; the real session ran with a higher one.

## How it was made

The frames are not a screen recording. They are rendered from the app's real Jetpack Compose screens by screenshot tests (Paparazzi) fed with the recorded prices and session data, with the test clock fixed to the demo time, and then assembled into the video. The same approach lets me check every screen state of the feature without a car or a charger.

## The system behind it

- Android app (Kotlin, Jetpack Compose): prices, charger control, history.
- A small home server (Raspberry Pi, Python) that watches prices every 15 minutes, pauses and resumes the car's charging, controls the wallbox and logs each session.
- Unit and regression tests on both sides; the server and app code for charging stays private.
