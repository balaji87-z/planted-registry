# planted-registry

The package store of the planted test organisation of [mad-act](https://github.com/balaji87-z/mad-act). It is a folder of plain files laid out the way npm, Yarn and pnpm expect a registry to answer. Every package in it is made up and does nothing, and none of them is on the real npm registry.

One version, `fast-cache-planted` 6.0.0, stands for a poisoned package: it has an install script that prints two lines. It was published here when the planted attack began and removed when it ended.

How the organisation was built and what the tool found: [planted/README.md](https://github.com/balaji87-z/mad-act/blob/main/planted/README.md).
