> We are working towards converting Mike's earlier V+V programs for [amplicon](https://github.com/AstrobioMike/genelab-utils/blob/main/GL-validate-amplicon) and [metagenomics](https://github.com/AstrobioMike/genelab-utils/blob/main/GL-validate-metagenomics) into forms that will fit into the larger V+V infrastructure Jonathan has been building for GeneLab [here](https://github.com/J-81/dp_tools).
>
> This page includes how to set up the environment and download the demo script he put together to show how things should ultimately be structured, as well as some general info and links 👍 

---
> **NOTE**  
> The dp-tools yaml below is out dated now, returning to this in the future (23-May-2023), I had trouble installing things with later versions of conda. We can use a later version of things now. Here is one process to install dp-tools:
> ```bash
> conda install -y -c conda-forge mamba
> mamba create -y -n dp-tools-1.1.9 -c conda-forge -c bioconda -c defaults python==3.10.6 samtools==1.16.1 pip==22.2.2
> conda activate dp-tools-1.1.9
> python -m pip install https://github.com/J-81/dp_tools/archive/refs/tags/1.1.9.tar.gz
> ```

---

## Installing dp_tools (outdated, see above note)
At the [dp_tools github](https://github.com/J-81/dp_tools), there is a conda environment yaml file we can use to set up the environment on our computers. We can download it with the following:

```bash
# curl -L -o dp_tools-condaEnv.yaml https://raw.githubusercontent.com/J-81/dp_tools/main/condaEnv.yaml
```

We previously installed conda when going through the [Metagenomics output validation testing and building page](Metagenomics-output-validation-testing-and-building), here is how we can use that to install dp_tools from the environment yaml file we just downloaded:

```bash
# conda env create -f dp_tools-condaEnv.yaml
```

And then we would activate that environment with:

```bash
# conda activate dp_tools
```

---

## Downloading demo script
We can download the demo we went through with Jonathan with the following:

```bash
curl -L -o jonathan-30-jun-2022-demo.py https://figshare.com/ndownloader/files/36114506
```

And if we're in the active dp_tools conda environment, running it should print out the following:

```bash
python jonathan-30-jun-2022-demo.py
```

```
↳'ROOT'                                                DIRECT:  [0] ALL:   [7]
 ↳'PreDrive Check'                                     DIRECT:  [0] ALL:   [7]
  ↳'Engine'                                            DIRECT:  [1] ALL:   [1]
   > check_engine_okay x 1
  ↳'Tires'                                             DIRECT:  [4] ALL:   [4]
   > check_if_wheel_flat x 4
  ↳'Fuel'                                              DIRECT:  [2] ALL:   [2]
   > check_gas x 1
********************************
                                        description             function  ...                                             kwargs                  config
index                                                                     ...
(ROOT, PreDrive Check, Engine)    check_engine_okay    check_engine_okay  ...  {'car': {'wheels': [{'isFlat': False}, {'isFla...                      {}
(ROOT, PreDrive Check, Tires)   check_if_wheel_flat  check_if_wheel_flat  ...                       {'wheel': {'isFlat': False}}                      {}
(ROOT, PreDrive Check, Tires)   check_if_wheel_flat  check_if_wheel_flat  ...                       {'wheel': {'isFlat': False}}                      {}
(ROOT, PreDrive Check, Tires)   check_if_wheel_flat  check_if_wheel_flat  ...                        {'wheel': {'isFlat': True}}                      {}
(ROOT, PreDrive Check, Tires)   check_if_wheel_flat  check_if_wheel_flat  ...                       {'wheel': {'isFlat': False}}                      {}
(ROOT, PreDrive Check, Fuel)              check_gas            check_gas  ...                {'cur_gas': 100, 'minimum_gas': 95}     {'minimum_gas': 95}
(ROOT, PreDrive Check, Fuel)           check_charge         check_charge  ...  {'cur_charge': <function <lambda> at 0x1102a58...  {'minimum_charge': 95}

[7 rows x 7 columns]
{'description': 'check_gas', 'function': 'check_gas', 'code': <FlagCode.GREEN: 20>, 'message': 'Gas tank is at 100. Which is above 95', 'code_level': 20, 'kwargs': {'cur_gas': 100, 'minimum_gas': 95}, 'config': {'minimum_gas': 95}}
```

---

## General info

The "Check-function definitions" section in the "jonathan-30-jun-2022-demo.py" file we downloaded above shows examples of how we want our functions to be structured – with a primary thing they definitely all need is to return a dictionary object with a FlagCode as a key and a message string as a value. 

The FlagCode class in the codebase is defined [here](https://github.com/J-81/dp_tools/blob/85374c4bdc29e10c8426c7367f7bc29b10f58caa/dp_tools/core/check_model.py#L45), and that and more can also be explored in the documentation [here](https://j-81.github.io/dp_tools/dp_tools/core/check_model.html).

The flag levels are arbitrary and which one we want to return for given conditions in a check will need to be decided for each particular function, but I think the majority will be HALT or GREEN for what we're checking.

Feel free to work towards things however you'd like, building out from what the "jonathan-30-jun-2022-demo.py" looks like and how that works. Meaning, if just focusing on the functions first makes sense, then do just that, or if connecting things in terms of the the functions and the "Protocol definition" is appealing, go that route, etc. 👍 

---


