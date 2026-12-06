# Bieber Niu

Shanghai-based student developer. I build small, complete products end to end — data
pipeline, Mini Program frontend, backend, and the trade-offs in between — and open-source
the whole thing.

## Projects

### [runners-route-book](https://github.com/bieberniu-cyber/runners-route-book) · 跑者路书
A running route guide for Shanghai's waterfront loops (陆家嘴 / 花木 / 南浦 / 世博).
Each loop is modeled as **nodes + segments** with surveyed distances, so the app can render
the route, plan a target distance, and attach thematic POIs and runner notes to the right
kilometre.

- WeChat Mini Program: route rendering, node/segment model, distance planning, POI aggregation
- Data: collected from OpenStreetMap and Tencent Location Services via Python tooling (~450 KB of scripts)
- ~17k lines, JavaScript + Python

### [fridge-keeper](https://github.com/bieberniu-cyber/fridge-keeper) · 冰箱管家
A fridge inventory app designed for elderly users. Photograph a food label → the app reads
the expiry date, sorts items by remaining shelf life, and warns before they expire.

- Local-first with an async sync queue: keeps working when the cloud is unreachable
- OCR post-processing into structured `{name, category, expiry}`; date arithmetic done in code, not by the model
- ~4.5k lines, JavaScript

## How I work

- Prefer boring, debuggable choices over clever ones
- Every feature has a degraded path: no cloud → local mode; no plugin → feature off, app still runs
- Put secrets in an ignored config file, keep a template in the repo

## Contact

GitHub issues on either repo are the fastest way to reach me.
