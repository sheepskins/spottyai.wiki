# Background

<img width="571" alt="Screenshot 2024-10-29 at 1 29 46 PM" src="https://github.com/user-attachments/assets/cc814c61-fe81-480c-9b0d-04d33f72a860">

This project has been set up to support research conducted for the paper hosted [here](https://github.com/sheepskins/spottyai/blob/main/paper/ACRA24_Collaborative_LLM_Embodied_Agents_for_Human_Robot_Interaction.pdf). 

This research is focused on evaluating the performance of collaborative AI systems in the context of human-robot interaction. A demo video can be found [here](https://www.youtube.com/watch?v=OxwSWkKiHaA). 

# Installation 
## Dependencies
* requirements.txt. 
* ROS Noetic. 
* Aruco Tracker 

## Install

Clone the repository into your catkin workspace:
`cd catkin_workspace\src`

`git clone git@github.com:sheepskins/spottyai.git`

`catkin_make`

`cd spottyai`

Install dependencies:

Make sure pip is updated, then install the required packages.

`pip install --upgrade pip`

`pip install -r requirements.txt`

# Bulk generation
SpottyAI is structured to bulk generate code with multiple AI systems on a series of prompts. 

1. Fill out trial_prompts.csv with your required prompts. 
2. Run bulk_generator.py
3. When code is sent to the human for review before execution enter 'exit' stop the timer and move onto the next generation. This will save the generated code in a python file for later execution. 
4. Repeat step 2 until all prompts have been generated for each config.  

# One-off usage
Each of these AI systems can be used independently as well. Simply run your selected config and you can input your prompt in the terminal when prompted. 

The system can also be used in code by importing the main function of each config and calling that with your required prompt. 

# GUI usage
Running the GUI will enable you to have a voice activated conversation with the AI. 
1. Hold down the push to talk to generate a command. 
2. If happy, send it to the robot. This will send the command as a prompt to the coder and reviewer system. 
3. If happy with the output, press GO to execute on the robot. 

# WARNING
Code is currently set up to be executed locally. This has the potential to cause damage to your system. Ensure that you are happy with the generated code before executing. Alternatively, set up code execution in a docker container. 


