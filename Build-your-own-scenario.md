# Build your own scenario

**Inductiva API** allows users to build their own scenarios and run simulations on them. In this way, users will be able to iterate over their parameters of choice as they wish, without needing to create input files for each of them. The main steps to build a scenario are:

- Template your input files with your parameters of choice.
- Create your scenario class that inherits from `inductiva.scenarios.Scenario`.
- Run your simulations.

## Template your input files

