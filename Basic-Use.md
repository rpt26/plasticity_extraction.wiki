Here is described a basic use case for the extraction of material properties from experimental data. 

An example input file is included in the package, inputs.py. This defines a small number of parameters to run the optimisation:

    model = 'ludwik'  
    model_params = [3000]  # e.g. max load for plasticity model
    exp_file = '3000.csv' # experimental data file as a string
    init_material_properties = [300, 300, 0.5] # these have to match the model being used

* The 'model' is a string which defines the [constitutive law](https://github.com/rpt26/plasticity_extraction/wiki/Constitutive-Laws), currently either 'ludwik' or 'voce'; this also defines the material properties that can be extracted. 
*The model parameters, at present, include only the maximum load, in Newtons, that the experimental spherical indentation test was run to. 
*The variable 'exp_file' is the filename of a csv containing experimental load-displacment data (in Newtons and microns respectively). 
*Finally init_material_properties is an initial guess to start the optimisation.

These are all changed by editing the file inputs.py.

The model is run with the command `python optimise_properties.py`