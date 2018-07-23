*Note*: Ensure that you have the env directory `MALMO_XSD_PATH` pointing to the correct Schemas folder.
If you are using the conda package for malmo, then you can do a :
`export MALMO_XSD_PATH=$CONDA_PREFIX/install/Schemas`.   




## Running the multi agent examples

The multi-agent examples can be run from the marlo directory.

Assuming malmo was installed with pip, you can start Minecraft on ports 1000 and 10001 
by running the following in a cmd terminal or shell:

```
python3 two_agent_minecraft_launch.py 
```

Once two minecraft windows appear, run the multi agent example with:

```
python3 -m examples.multiagentexample --turn_based --rollouts 10  --mission_file mob_chase.xml
```
or for the full Chainer RL experience: