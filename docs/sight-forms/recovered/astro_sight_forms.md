---
title: Astro Navigation Sight Forms
papersize: a4
geometry: margin=10mm
---

<style>
@page { size: A4; margin: 10mm; }
body { font-family: Arial, Helvetica, sans-serif; font-size: 9pt; }
.page { page-break-after: always; }
.page:last-child { page-break-after: auto; }
h1 { text-align: center; font-size: 18pt; margin: 0 0 7mm; }
h2 { font-size: 11pt; margin: 5mm 0 2mm; border-bottom: 1px solid #111; }
table { border-collapse: collapse; width: 100%; table-layout: fixed; margin-bottom: 4mm; }
th, td { border: 1px solid #222; padding: 2mm 1.5mm; vertical-align: middle; }
th { background: #eee; text-align: center; }
.label { font-weight: 700; background: #f7f7f7; }
.blank { height: 8mm; }
.tall { height: 11mm; }
.units { font-size: 7pt; font-weight: 400; }
.small th, .small td { font-size: 7.5pt; padding: 1.6mm 1mm; }
.tiny th, .tiny td { font-size: 7pt; padding: 1.3mm .8mm; }
.twocol { display: grid; grid-template-columns: 1fr 1fr; gap: 5mm; }
.note { font-size: 7.5pt; }
</style>

<div class="page">

# Five Consecutive Sights

## Common details

<table>
<tr><td class="label">Date<br><span class="units">dd mmm yy</span></td><td></td><td class="label">Body</td><td></td><td class="label">Reduction time<br><span class="units">middle sight, hh:mm:ss</span></td><td></td></tr>
<tr><td class="label">DR latitude<br><span class="units">ddd mm.m N/S</span></td><td></td><td class="label">DR longitude<br><span class="units">ddd mm.m E/W</span></td><td></td><td class="label">Height of eye</td><td></td></tr>
<tr><td class="label">Index error</td><td></td><td class="label">Index correction<br><span class="units">minutes +/-</span></td><td></td><td class="label">Dip correction<br><span class="units">minutes</span></td><td></td></tr>
</table>

## Almanac, assumed position, and LHA

<table>
<tr><td class="label">GHA (hrs)</td><td></td><td class="label">+ Correction<br><span class="units">mins/secs</span></td><td></td><td class="label">GHA</td><td></td></tr>
<tr><td class="label">Assumed Long<br><span class="units">ddd mm.m E/W</span></td><td></td><td class="label">LHA</td><td></td><td class="label">Assumed Lat<br><span class="units">degrees N/S</span></td><td></td></tr>
</table>

## Hc / declination / azimuth working

<table class="tiny">
<tr><th>#</th><th>LHA</th><th>Lat</th><th>Hc</th><th>d</th><th>Hc + d</th><th>Z</th><th>180/360</th><th>Zn</th><th>Dec (hrs)</th><th>d diff.</th><th>Dec</th></tr>
<tr class="blank"><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>2</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>3</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>4</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>5</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

## Sight reductions

<table class="small">
<tr><th>#</th><th>Time<br><span class="units">hh:mm:ss</span></th><th>Hs</th><th>Index Error</th><th>Dip</th><th>Apparent Alt</th><th>Main / Alt Correction</th><th>Ho</th><th>Hc</th><th>Intercept<br><span class="units">T/A, nm</span></th></tr>
<tr class="blank"><td>1</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>2</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>3</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>4</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>5</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

<p class="note">Intercept convention: Ho - Hc. Positive = towards, negative = away.</p>

</div>

<div class="page">

# Noon Sight

## Common details

<table>
<tr><td class="label">Date<br><span class="units">dd mmm yy</span></td><td></td><td class="label">Body</td><td>Sun</td><td class="label">LAN / sight time<br><span class="units">hh:mm:ss</span></td><td></td></tr>
<tr><td class="label">DR latitude<br><span class="units">ddd mm.m N/S</span></td><td></td><td class="label">DR longitude<br><span class="units">ddd mm.m E/W</span></td><td></td><td class="label">Height of eye</td><td></td></tr>
<tr><td class="label">Index error</td><td></td><td class="label">Index correction<br><span class="units">minutes +/-</span></td><td></td><td class="label">Dip correction<br><span class="units">minutes</span></td><td></td></tr>
</table>

<div class="twocol">
<div>

## Altitude reduction

<table>
<tr><td class="label">Hs</td><td></td></tr>
<tr><td class="label">Index Error</td><td></td></tr>
<tr><td class="label">Dip</td><td></td></tr>
<tr><td class="label">Apparent Alt</td><td></td></tr>
<tr><td class="label">Main / Alt Correction</td><td></td></tr>
<tr><td class="label">Ho</td><td></td></tr>
<tr><td class="label">Zenith Distance<br><span class="units">90° - Ho</span></td><td></td></tr>
</table>

</div>
<div>

## LAN / GHA working

<table>
<tr><td class="label">Watch time</td><td></td></tr>
<tr><td class="label">Correction</td><td></td></tr>
<tr><td class="label">GMT</td><td></td></tr>
<tr><td class="label">GHA (hrs)</td><td></td></tr>
<tr><td class="label">+ Correction<br><span class="units">mins/secs</span></td><td></td></tr>
<tr><td class="label">GHA / longitude</td><td></td></tr>
<tr><td class="label">Notes</td><td></td></tr>
</table>

</div>
</div>

## Declination and latitude

<table>
<tr><th>Declination (hrs)</th><th>d difference</th><th>Declination</th><th>ZD</th><th>Same / contrary name</th><th>Latitude result</th></tr>
<tr class="tall"><td></td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

## Optional bracket observations around noon

<table class="small">
<tr><th>#</th><th>Time<br><span class="units">hh:mm:ss</span></th><th>Hs</th><th>Rising / falling</th><th>Notes</th></tr>
<tr class="blank"><td>1</td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>2</td><td></td><td></td><td></td><td></td></tr>
<tr class="blank"><td>3</td><td></td><td></td><td></td><td></td></tr>
</table>

<p class="note">Position format: lat/long ddd mm.m; time hh:mm:ss; date dd mmm yy.</p>

</div>
