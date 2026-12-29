# AddisSchool TV Player Test

Tiny static test page for the Tizen TV app YouTube error 153
(missing client identity) test. Production addisschool.com is not used.

Usage: `https://<service>.onrender.com/?v=VIDEO_ID`

- ES5, Tizen 3.0 / Chromium M47 compatible.
- Loads YouTube IFrame API from this hosted origin so YouTube sees a
  real embedder identity.
- postMessage to parent: `loading`, `ready`, `state`
  (playing/paused/ended/buffering/cued/unstarted), `error` (with code).
- postMessage commands from parent: `play`, `pause`, `stop`,
  `seek` (`seconds`), `load` (`videoId`).

Deploy: Render static site, free plan, publish path `.` (see render.yaml).
