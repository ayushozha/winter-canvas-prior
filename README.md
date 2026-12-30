# Canvas Prior

Explore how much a small group’s response to a painting should shift a second group’s estimate.

[Open Canvas Prior](https://winterlabs.srv1165436.hstgr.cloud/canvas-prior/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/canvas-prior/watch.html) · [Read the project notes](projects/canvas-prior/README.md)

[![Canvas Prior film poster](projects/canvas-prior/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/canvas-prior/watch.html)

Built for [ArtEmotion-28 · SemEval 2027 ST2](https://github.com/artemotion-28/artemotion-28). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/canvas-prior/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/canvas-prior/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py canvas-prior
```

To test the hosted app and film playback, run `python test/flows.py canvas-prior --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/canvas-prior/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/b629026505c9d953a981ae38e6973d7a48311fbb/projects/canvas-prior/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/b629026505c9d953a981ae38e6973d7a48311fbb/motion/canvas-prior) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/canvas-prior.mp4). The film’s SHA-256 digest is `4f3f55acd7a5c61ff9b75a131505fa01d0eaa9234dff7db70c5da8cb189f77dd`.
