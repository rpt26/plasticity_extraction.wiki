The aim is to expand the range of constitutive laws support by this project. Currently two quasi-static plasticity models are included, the Ludwik-Holloman and Voce.

### Ludwik-Holloman

This expects three material [parameters, the yield stress, a work hardening coefficient, _K_, and a work hardening exponent, _n_. The model parameters that need be defined in the inputs file is only the load in Newtons, i.e. in the input.py file there must be lines of the type:

    init_material_properties = [<yield stress>, <_K_>, <_n_>]
    model_params = [<load>]


### Voce

The Voce model also expects three material parameters, this time a yield stress, a saturation stress and a characteristic strain. The load is again the only model parameter at present. The lines in the input file must read:

    init_material_properties = [<yield stress>, <_K_>, <_n_>]
    model_params = [<load>]