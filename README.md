# Geant4 Projects

Personal Geant4 simulation projects and examples.

## Structure
- `examples/` - Learning examples and tutorials
- `my-simulations/` - Custom simulation projects
- `docs/` - Documentation and notes

## Setup
Requires Geant4 installation at: `~/geant4/geant4-install/`

## Usage
```bash
cd my-simulations/project-name
mkdir build && cd build
cmake ..
make
./simulation
## 4. Start with a simple example

```bash
# Copy a Geant4 example to start with
cd examples
cp -r ~/geant4/geant4-install/share/Geant4*/examples/basic/B1 ./basic-example
cd basic-example

# Remove the build directory (we don't track builds)
rm -rf build
