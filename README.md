# viz-ikemen-playground

This repository is a proof of concept showing the power of viz-ikemen as a tool, please refer to [this](https://github.com/JohnAsaro/viz-ikemen) repository if you want to actually use the tool.

 Viz Ikemen is a tool that can be used to train autonomous agents to play the game Ikemen GO entirely with visual information. Ikemen GO is an open source fighting game built in the GO programming language. Viz Ikemen uses the games "VS" mode as an enviornment to train agents to battle CPU opponents in Ikemen GO. 

The repository contains the following:
1. viz-ikemen
2. `./ikemen_wrapper_base.py` a base wrapper for ikemen go that allows for external control of an agent in the enviornment without any dependency on a specific machine learning model 
3. `./ikemen_random_launch.py` a file that uses the base wrapper to make an agent in the enviornment do random actions 
4. `./ikemen_wrapper_sb3_dqn.py` which is a wrapper that uses the stablebaselines3 implementation of a deep q network to train an agent in the environment on visual information.
5. `./DQN_results` which contains a trained model, the tensorboard logs, the parameters I used, a log of the results of the matches during training, and a plot showing that the model found a strategy that beat its opponent 100% of the time by its 75th iteration. 
## Setup Instructions

1. Clone [this fork of Ikemen GO](https://github.com/JohnAsaro/Ikemen-GO) into a folder 
2. Build the game in that folder (if the provided screenpack in future versions of Ikemen-GO causes issues, note this was built with [this](https://github.com/ikemen-engine/Ikemen_GO-Elecbyte-Screenpack/tree/f5d97fcd33f452b8cfd40f8981a1c15b5478cda2) edition of the screenpack in mind.) A new folder will be created in the Ikemen-GO directory called bin. Drag the compiled binary to the Ikemen-GO directory, and rename the binary to Ikemen_GO
3. Clone this current repository into a second folder 
4. Paste the contents of the first folder into the second. The following files from this repository must be preserved:
   - `external/script/external_interface.lua`
   - `external/script/main.lua`

## Whats actually happening?

The reason we have to compile my fork of Ikemen GO is that the communication between the game and Python wrapper happens through a SQL database called bridge.db. This obviously doesn't work natively, so I made the following modifications:
   - Added the fps parameter to the quick launch 
   - Adding SQLite functionality to the compiled game file
   - Adding a function in the games code that writes the screen buffer to bridge.db

Actions are actually called in the game through the lua script external_interface.lua. We have 1 action for any unique combination of inputs that can cause KFM to do something, each action corresponds to a map defined the as defined by external.zss in kfm_env, which is why we must have our action space match that map. 

The pipeline is: Python wrapper writes an action to bridge.db, external_interface.lua recognizes this and changes the map in the zss script, the zss script has KFM do one of the defined actions. On each in game tick, the screen buffer is also written to bridge.db, we always take the latest screen buffer as an observation when training the learner.

## Results

After training a model for with a DQN 2048000 steps, it converged to a 100% winrate against the level 1 CPU training partner. It did not need the full training time to find this solution, found its solution 30% into its training (on its 75th iteration out of 250).

These results, the model trained, and hyperparameters used can be found in DQN_results respectively.

A video of a first to 10 between the DQN trained model and a level 1 Kung Fu Man CPU can be found [here](https://www.youtube.com/watch?v=XqVZMRcSQfY). 

