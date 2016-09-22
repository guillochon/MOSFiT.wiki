MOSFiT tutorial

1. Defining parameters
2. Creating models
3. Writing modules

### Defining parameters

The simplest exercise involves specifying which model parameters should be free and fixed, and what distributions the parameters should be drawn from if a given parameter is free. This is performed using a `parameters.json` file, of which a default example is provided within each model shipped with MOSFiT. When running MOSFiT, the program looks first for a `parameters.json` file in the directory it is being run from, unless the file's location is specified explicitly using the `-P` flag.

### Creating models

### Writing modules