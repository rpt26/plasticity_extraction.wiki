Here is described a basic use case for the extraction of material properties from experimental data. 

An example input file is included in the package, inputs.py. This defines a small number of parameters to run the optimisation:

    sample_modulus = 117 # GPa
    sample_poisson = 0.33 # unitless
    indenter_radius = 1 # mm
    exp_filename = 'AnnealedCopper.csv'
    model = 'Ludwick' 
    material_variables = [400, 400, 0.5]
    coeff_of_friction = 0.2
    seeds = 80 
    num_cores = 1

* `sample_modulus` and `sample_poisson` are the elastic constants needed to model the elastic response of the material, assuming an isotropic response.
* The `indenter_radius` is the size, in millimeters, of the spherical indenter.
* `exp_filename` is simply the filename of the (comma separated) load displacement data, though can be a full path for files elsewhere (../ or ./ etc.). This should be in newtons and microns.
* The `model` is a string which defines the [constitutive law](https://github.com/rpt26/plasticity_extraction/wiki/Constitutive-Laws), currently either 'ludwick' or 'voce'; this also defines the material properties that can be extracted. 
* `material_variables` is a list or array containing initial guesses for values of the parameters of the constitutive law.
* `coeff_of_friction` Is a fixed parameter for the model, i.e. is not altered by the optimisation algorithm, but can be altered. Studies have shown 0.2 to be a reasonable value.
* `seeds` relates to the resolution of the FE mesh blow the indenter, high values will give more accurate results but will take longer to compute. Insufficient resolution will manifest as a non-smooth load-displacement curve.
* `num_cores` is the CPUs that Abaqus will use to run the simulation. 1 is a default, add more if you have them available.

These are all changed by editing the file inputs.py.

The model is run with the command `python optimise_properties.py`