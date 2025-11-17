# Muslim-calendar-api
A developer-friendly, open-source prayer times API maintained by the team behind Muslim Calendar App.
--- FILE: README.md ---

# Muslim Prayer Times API (Open Source) 🕌

A developer-friendly, open-source prayer times API maintained by the team behind **Muslim Calendar App**. Perfect for websites, apps, IoT devices, masjid displays, and educational projects.

This repository is designed for SEO discoverability: clear keywords, helpful examples, and a friendly, non-scraping approach that respects source data and encourages proper attribution.

**Live project / app:** Muslim Calendar App — add your download link here.

---

## Why this repo exists

Developers often search for `muslim pro api`, `muslim prayer times api`, and `prayer times wrapper`. Rather than offering a closed, brittle scraper, this project provides a reliable, documented API wrapper and examples that are easy to adapt and deploy.

We prioritize:

* Accuracy (trusted calculation methods)
* Transparency (clear sources and attribution)
* Developer experience (copy-paste examples)
* SEO-friendly documentation to help developers discover and link to the project

---

## Features

* Daily prayer times (Fajr, Sunrise, Dhuhr, Asr, Maghrib, Isha)
* Monthly prayer calendar endpoint
* Hijri date
* Qibla direction
* Examples in Python, Node.js, and PHP
* Docker-ready for quick deployment
* MIT License (free to use for commercial and non-commercial projects)

---

## API Endpoints (example)

**Get today's prayer times**

```
GET /api/timings?lat=25.2048&lon=55.2708&method=2
```

**Get monthly calendar**

```
GET /api/calendar?month=11&year=2025&lat=25.2048&lon=55.2708&method=2
```

**Get qibla direction**

```
GET /api/qibla?lat=25.2048&lon=55.2708
```

---

## Python (Flask) - sample server

**File:** `app.py`

```python
from flask import Flask, jsonify, request
from datetime import date
import requests

app = Flask(__name__)

ALADHAN_BASE = "https://api.aladhan.com/v1"

def aladhan_timings(lat, lon, method=2, date_str=None):
    if date_str is None:
        date_str = date.today().isoformat()
    url = f"{ALADHAN_BASE}/timings/{date_str}"
    params = {"latitude": lat, "longitude": lon, "method": method}
    r = requests.get(url, params=params, timeout=10)
    r.raise_for_status()
    return r.json().get("data", {})

@app.route('/api/timings')
def timings():
    lat = request.args.get('lat')
    lon = request.args.get('lon')
    method = int(request.args.get('method', 2))
    if not lat or not lon:
        return jsonify({"error": "lat and lon required"}), 400
    data = aladhan_timings(float(lat), float(lon), method)
    return jsonify({
        "location": {"lat": lat, "lon": lon},
        "date": data.get('date', {}),
        "timings": data.get('timings', {})
    })

@app.route('/api/qibla')
def qibla():
    lat = request.args.get('lat')
    lon = request.args.get('lon')
    if not lat or not lon:
        return jsonify({"error": "lat and lon required"}), 400
    url = f"{ALADHAN_BASE}/qibla/{lat}/{lon}"
    r = requests.get(url, timeout=10)
    r.raise_for_status()
    return jsonify(r.json().get('data', {}))

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

## Examples / Clients

### Python client (python-example.py)

**File:** `python-example.py`

```python
import requests

BASE = 'http://127.0.0.1:5000'
resp = requests.get(f'{BASE}/api/timings', params={'lat':25.2048,'lon':55.2708})
print(resp.json())
```

### Node.js example (node-example.js)

**File:** `node-example.js`

```js
// Simple Node script to call the local API
const fetch = require('node-fetch');
(async () => {
  const res = await fetch('http://127.0.0.1:5000/api/timings?lat=25.2048&lon=55.2708');
  const json = await res.json();
  console.log(json);
})();
```

---

## Docker (optional)

**File:** `Dockerfile`

```
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python","app.py"]
```

**File:** `requirements.txt`

```
Flask>=2.0
requests>=2.28
```

---

## .gitignore

```
__pycache__/
*.pyc
.env
venv/
```

---

## LICENSE (MIT)

```
MIT License

Copyright (c) 2025 Muslim Calendar App

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

[Full MIT text here — paste the full standard MIT license when publishing]
```

---

## SEO & Copy Guidelines (README content to optimize)

Include the following in your published repo README (we already include them above):

* Primary keywords in title and first H1: `muslim prayer times api`, `muslim pro api`, `prayer times api`.
* Add a short 2–3 paragraph introduction that mentions dev use-cases (IoT, masjid displays, websites, automation).
* Provide clear download / app links — use absolute URLs to your product pages, App Store, Play Store.
* Add a "Usage" section with code snippets (Python, Node) — it increases time-on-page and snippet sharing.
* Encourage issues & forks: "Contribute if you can" — engagement signals help GitHub SEO.
* Add a license and clear attribution to data sources (e.g., AlAdhan) to avoid scraping claims.

---

## Publishing checklist (quick)

1. Create a new GitHub repo named one of the suggested keyword-rich names.
2. Copy files from this repo doc into the repo root.
3. Set repo description and topics: `muslimprayer`, `prayer-times`, `islamic`, `api`, `muslimpro`, `hijri`.
4. Add links to your website and app stores in the README.
5. Create a short `release` (v1.0) and pin the README to the repo homepage.
6. Share the repo link on relevant dev communities (StackOverflow, Dev.to, Reddit r/learnprogramming), product pages, and Twitter/X.

---

## Attribution / Ethics

This project uses the AlAdhan API for calculation & timing data. We recommend using official APIs and widgets where available and avoiding scraping closed commercial services. If you link to or reference other projects, do so respectfully.

---

## Support

Create an issue or open a PR. If you want help publishing this repo (I can generate the files ready-to-paste), say so.

---
