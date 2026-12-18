# QNative Learn

The site [learn.qnative.site](https://learn.qnative.site): a free, interactive book on quantum mechanics and quantum
computing, with live circuits, questions, games and runs on IBM Quantum.

The book's sources are in [quantag/qnative](https://github.com/quantag/qnative/tree/main/learn). This repository only
publishes them: `.github/workflows/deploy.yml` builds the site from there and deploys it with GitHub Pages, on every
push, by hand (Actions → deploy → Run workflow) and every hour.
