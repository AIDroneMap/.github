# AI Drone Map

**Every machine, one command.**

Open source drone mapping. AIDroneMap turns drone photos into orthophotos, elevation models, point clouds and 3D models on your own computer. The goal is one job spread across every CPU and GPU you can reach, paid only while it runs.

## Download the app

- **[Download AIDM UI](https://aidronemap.org/try/)**, the app for pilots.
- **[Read the operator guide](https://aidronemap.dev/ui/install-and-test/)** to install and use it.

AIDM UI runs on a Mac with Apple silicon, on Windows 11 and on Linux. The download page says what the computer needs. The setup screens check the computer, install the engine and offer a sample job. Then you bring in your photos, choose the settings, and view or download the results.

The current version is 0.3.1, an early release for testing. Its [release page](https://github.com/AIDroneMap/aidm-ui/releases/tag/v0.3.1) has the files and their checksums. A new installation gets task API 2.9.1 with engine 0.5.0. In the sample runs on Windows Server, the map did not show the surface model, which is a download there ([aidm#347](https://github.com/AIDroneMap/aidm/issues/347)).

## Use it from a terminal

You need Docker and, for the download, the `hf` command of Hugging Face.

Download a real survey, 73 images of a vineyard:

```
hf download AIDroneMap/aidm-vineyard-small --repo-type dataset --include "images/*" --local-dir datasets/vineyard
```

Process it with the latest engine, 0.5.1:

```
docker run -ti --rm -v $(pwd)/datasets:/datasets ghcr.io/aidronemap/aidm:0.5.1 --project-path /datasets vineyard
```

Or run task API 2.9.1, which has engine 0.5.0 inside, and open http://localhost:3000 in a browser:

```
docker run -p 3000:3000 ghcr.io/aidronemap/aidm-api:2.9.1
```

The API is compatible with NodeODX, so WebODM and other existing clients can use it as a processing node.

## Why AIDroneMap

Drones capture more images, at higher resolution, than ever before. Turning them into orthophotos, elevation models, point clouds and 3D models takes serious computing power, and that power costs money. Today the usual choice is a machine big enough for your largest job that sits idle most of the time, or a long wait.

AIDroneMap starts from a different idea: compute you rent by the second, or already own, joined into one pool for as long as a job needs it and released when the job ends. The cloud layer that will do this is planned.

## Repositories

| Repository | What it is | Status |
| --- | --- | --- |
| [aidm](https://github.com/AIDroneMap/aidm) | The photogrammetry engine, forked from [ODX](https://github.com/WebODM/ODX) | [0.5.1](https://github.com/AIDroneMap/aidm/releases/tag/v0.5.1) released |
| [aidm-api](https://github.com/AIDroneMap/aidm-api) | The task API, forked from [NodeODX](https://github.com/WebODM/NodeODX) and compatible with it | [2.9.1](https://github.com/AIDroneMap/aidm-api/releases/tag/v2.9.1) released |
| [aidm-ui](https://github.com/AIDroneMap/aidm-ui) | The app for a single operator, written from scratch: installs the engine, runs jobs, shows and exports the results | [0.3.1](https://github.com/AIDroneMap/aidm-ui/releases/tag/v0.3.1) released, for testing |
| Cloud layer | A scheduler with connectors to run jobs on Modal, other GPU clouds billed by the second, your own machines or a cluster | Planned |

Each piece works on its own and speaks one open, NodeODX-compatible task API.

## Open datasets

Real surveys at the size AIDM is built for, published on [Hugging Face](https://huggingface.co/AIDroneMap) under CC BY 4.0. Every image is exactly as the drone recorded it, with RTK-corrected positions. Each set has a manifest with the SHA-256 of every file and a zip of the same images to [send to the task API](https://aidronemap.dev/datasets/sending/).

| Dataset | Images | Size | Drone | Used for |
| --- | --- | --- | --- | --- |
| [aidm-vineyard-small](https://huggingface.co/datasets/AIDroneMap/aidm-vineyard-small) | 73 | 0.8 GiB | DJI Mavic 3M | Every release test of the engine, the sample job of AIDM UI and the default benchmark |
| [aidm-vineyard](https://huggingface.co/datasets/AIDroneMap/aidm-vineyard) | 145 | 1.6 GiB | DJI Mavic 3M | Matching on repetitive vegetation |
| [aidm-industrial-rtk](https://huggingface.co/datasets/AIDroneMap/aidm-industrial-rtk) | 503 | 2.4 GiB | DJI Matrice 4E | Benchmarks at the size of a normal job: oblique 3D and accuracy |
| [aidm-solar-park](https://huggingface.co/datasets/AIDroneMap/aidm-solar-park) | 905 | 7.9 GiB | DJI Mavic 3M | The large benchmark: repetitive panels, reflections, densification and meshing |

AIDroneMap has published no speed or accuracy numbers yet. Every claim will name the dataset and the commit it used.

## Principles

- **Simple to deploy, simple to use.** One engine image, one command to run it, one URL to point a client at.
- **Keep your tools.** The API is compatible with NodeODX, and the engine keeps the options and output files of ODX.
- **Pay only while it runs.** No machine left idle, and no single cloud provider required.
- **Measured in public.** Every speed or accuracy claim comes with a benchmark, with the method and the datasets published.
- **Open and independent.** The engine is licensed AGPL-3.0, and there are no paid features in it.

## Roadmap

Target dates, subject to change as the work progresses.

| Phase | Target | Focus |
| --- | --- | --- |
| Foundation | Oct to Nov 2026 | Engine fork, Linux images for x86-64 and arm64, smoke tests on real images, open test datasets, GPU paths proven by the release test, the first AIDM UI with a signed Mac app (done) |
| Measure and compute | Dec 2026 to Jan 2027 | Per-stage profiling, first public benchmark numbers, first cloud connector |
| Speed and pipelines | Feb to Mar 2027 | First speedups, pipeline files, CLI and MCP server, a mixed CPU and GPU pool |
| AI stages and 1.0 | Apr to Jun 2027 | Dataset pre-flight check, AI masking, documentation, public 1.0 of the engine, the task API and AIDM UI |

Released since the foundation: a native Windows engine, and AIDM UI that installs it on Windows 11. The [full roadmap](https://aidronemap.org/roadmap/) is on the website.

## Get involved

- Questions and ideas: the Discussions tab of each repository.
- Bugs: open an issue in the repository concerned.
- Code: read the [contributing guide](https://github.com/AIDroneMap/.github/blob/main/CONTRIBUTING.md). Every commit needs a DCO sign-off.
- Security problems: use **Report a vulnerability** in the repository's Security tab, not a public issue.

## Credits

AIDM builds on [ODX](https://github.com/WebODM/ODX) and the [WebODM](https://github.com/WebODM) project, on [OpenDroneMap](https://github.com/OpenDroneMap) where it all began, and on OpenSfM, OpenMVS, PDAL, GDAL and Entwine. Thank you to everyone who built them.

AIDroneMap is an independent project. It is not affiliated with or endorsed by WebODM or OpenDroneMap.

## Links

- Website: [aidronemap.org](https://aidronemap.org)
- Documentation: [aidronemap.dev](https://aidronemap.dev)
- Datasets: [huggingface.co/AIDroneMap](https://huggingface.co/AIDroneMap)

## Maintainer and sponsor

AIDroneMap is maintained by [Dimitri Albino](https://github.com/DimitriAlbino) and sponsored by [ITALDRONI](https://italdroni.it). Sponsorship never buys features: everything in the engine stays open.
