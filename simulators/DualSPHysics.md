## DualSPHysics simulator

DualSPHysics is a Smoothed-Particle Hydrodynamics (SPH) simulator. The simulator is usually configured by a single file with the extension `.xml`. This file contains all the information about the simulation, including the geometry, the physical properties of the fluids, the boundary conditions, the numerical parameters, and the output files. Sometimes the configuration can also use extra geometry files. 

The default name used for the configuration file is `config.xml`. However, you can use any name for the configuration file when running the simulation, e.g., `my_simulation.xml`:

```python
import inductiva

# Download the configuration files into a folder
input_dir = inductiva.utils.files.download_from_url(
    "https://storage.googleapis.com/inductiva-api-demo-files/"
    "dualsph-flow-cylinder.zip"
)

commands = [{"cmd": "gencase config flow_cylinder -save:all", "prompts": []},
{"cmd": "dualsphysics flow_cylinder flow_cylinder -dirdataout data -svres", "prompts": []},
{"cmd": "partvtk -dirin flow_cylinder/data -savevtk flow_cylinder/PartFluid -onlytype:-all,+fluid", "prompts": []}]

# Initialize the Simulator
dualsphysics = inductiva.simulators.DualSPHysics()

# Run simulation with config files in the input directory
task = dualsphysics.run(input_dir=input_dir,
                     commands=commands)

task.get_output()

```