# SubGrader plugin repository for N.I.N.A.

Test builds of SubGrader, a N.I.N.A. plugin that grades light frames and sorts them into Accepted, Review and Rejected
folders. This repository only hosts the plugin list and the release packages; it holds no source code.

## Install in N.I.N.A.

1. In N.I.N.A., open Options > General, find the plugin repositories list and add this URL:

   `https://raw.githubusercontent.com/danamatson/NINA-SubGrader-plugins/main`

2. Open Plugins > Available, find SubGrader and install it, then restart N.I.N.A.

Requires N.I.N.A. 3.2.0.9001 or later.

## Layout

- `plugins/manifests`: the plugin list N.I.N.A. reads (`<repository URL>/plugins/manifests`, a JSON array of manifests).
- `releases/`: the plugin packages the manifests point to. N.I.N.A. checks each package's SHA256 before installing it.
