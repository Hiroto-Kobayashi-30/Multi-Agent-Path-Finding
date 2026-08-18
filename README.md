# LaCAM-MAPF

[![MIT License](http://img.shields.io/badge/license-MIT-blue.svg?style=flat)](LICENSE)
[![CI](https://github.com/Kei18/lacam0/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Kei18/lacam0/actions/workflows/ci.yml)

**LaCAM-MAPF** is a C++17 implementation of **LaCAM (Lazy Constraints Addition for Multi-Agent Path Finding)** for solving **Multi-Agent Path Finding (MAPF)** problems.

The implementation has been cleaned up and refactored from the original LaCAM repositories with an emphasis on **clarity, extensibility, and experimentation**.

It includes several techniques from recent LaCAM research, including tree rewiring, node reinsertion, random restart, non-deterministic node extraction, PIBT swap, and hindrance handling.

## Features

* 🚀 LaCAM-based Multi-Agent Path Finding solver
* 🧩 Modular and extensible C++17 implementation
* 🌳 Tree rewiring (LaCAM*)
* 🔄 Node reinsertion
* 🎲 Random restart
* ⚡ Non-deterministic node extraction
* 🔀 PIBT swap
* 🚧 Hindrance handling
* 🧪 Built-in CTest support
* 📊 Compatible with the MAPF Visualizer
* 🔬 Experiment utilities through `mapf-lib-exp`

## Requirements

* **CMake ≥ 3.16**
* **C++17-compatible compiler**
* `make`
* Git

## Build

Clone the repository together with its submodules:

```sh
git clone --recursive https://github.com/Kei18/lacam-mapf.git
cd lacam-mapf
```

Build the project:

```sh
cmake -B build
make -C build -j4
```

The executable will be generated at:

```text
build/main
```

## Usage

Run the solver with a MAPF scenario and map:

```sh
build/main \
  -i assets/random-32-32-10-random-1.scen \
  -m assets/random-32-32-10.map \
  -N 400 \
  -v 3
```

The resulting solution will be written to:

```text
build/result.txt
```

To see all available command-line options:

```sh
build/main --help
```

## Visualization

The generated MAPF solutions can be visualized using the companion **mapf-visualizer** project.

For example:

```sh
mapf-visualizer \
  assets/random-32-32-10.map \
  build/result.txt
```

This makes it possible to inspect the resulting multi-agent paths and solver behavior visually.

## Implemented Techniques

The current implementation includes the following techniques from recent MAPF research:

| Technique                         | Reference                                   |
| --------------------------------- | ------------------------------------------- |
| Tree rewiring (LaCAM*)            | [IJCAI-23](https://kei18.github.io/lacam2)  |
| Node reinsertion                  | [AAAI-23](https://kei18.github.io/lacam)    |
| Random restart                    | [IJCAI-23](https://kei18.github.io/lacam2)  |
| Non-deterministic node extraction | [AAMAS-24](https://kei18.github.io/lacam3)  |
| PIBT swap                         | [IJCAI-23](https://kei18.github.io/lacam2)  |
| Hindrance                         | [SoCS-25](https://arxiv.org/abs/2505.12623) |

### Roadmap

The following techniques may be integrated in future versions:

* Regret learning — [SoCS-25](https://arxiv.org/abs/2505.12623)
* Iterative refinement / Large Neighborhood Search (LNS) — [IROS-21](https://kei18.github.io/mapf-IR/)

## Experiment Utilities

For benchmarking and large-scale experiments, this repository can be used with **mapf-lib-exp**, a Julia-based experiment framework.

### Setup

Add the experiment framework as a submodule:

```sh
git submodule add git@github.com:Kei18/mapf-lib-exp.git scripts
```

Then run its setup script:

```sh
sh scripts/setup.sh
```

### Running Experiments

Start Julia with the project environment and automatic threading:

```sh
julia --project=scripts/ --threads=auto
```

Then run the experiment configuration:

```julia
include("scripts/eval.jl")
main("scripts/config/mapf-bench.yaml")
```

Experiment results will be stored in:

```text
../data
```

## Testing

Run the project's test suite with CTest:

```sh
ctest --test-dir ./build
```

## Code Formatting

Install the repository's pre-commit hooks:

```sh
pre-commit install
```

After installation, formatting and configured checks can be run automatically before commits.

## Project Structure

```text
.
├── assets/              # MAPF maps, scenarios, and visualization assets
├── scripts/              # Experiment utilities
├── src/                  # LaCAM implementation
├── test/                 # Tests
├── CMakeLists.txt        # CMake build configuration
├── LICENSE.txt           # MIT License
└── README.md             # Project documentation
```

## Research

LaCAM is a family of algorithms for solving Multi-Agent Path Finding problems.

For the latest research, advanced techniques, and publications, see the official LaCAM project page:

https://kei18.github.io/lacam-project/

This repository focuses on providing a clean and extensible implementation suitable for experimentation and further development.

## License

This project is released under the **MIT License**.

See [LICENSE.txt](LICENSE.txt) for the complete license text.
