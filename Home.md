# Spaceships & Aliens (Two-Stage - Classic Version)

This guide explains how the game code works and how to make modifications. 


## Main Files and Folders

- **`/src/experiment.ts`** – Contains all game logic. Most changes to the game will happen here, such as the number of rounds, probability assignments, etc.

- **`index.html`** – Defines the structure of the project. This includes game instructions, image placement, and image loading.

- **`styles.css`** – Handles visual adjustments like fonts, background colors, spacing, margins, and image alignment. CSS resources can be easily found online or through ChatGPT.

- **`/img` folder** – Stores images used in the experiment. The `old` subfolder contains inactive images kept for reference.

- **`/data` folder** – Stores experiment data. A CSV file is saved here whenever someone exits the game window or completes the task.  
  ⚠ **Note:** Merge conflicts may occur if a CSV file gets saved while you are making local changes. Always run `git pull` before `git push` to avoid conflicts.  


📖 Read more: [Using Git for Version Control](https://docs.google.com/document/d/1VK76DokzWm9-akg3yU-NRGyrnWGtrcxrbPOq5-lQRLU/edit?pli=1#heading=h.ds1v8pkhwica).


## Key Variables

This game involves different stages, rounds, and player actions. Players can make choices, earn rewards, and progress through various stages. The code controls game logic, tracks progress, and handles rewards.

### Rounds & Stages
- **`round`** – Tracks the current round number (initially set to 1).  
- **`practiceRounds`, `mainRounds`** – Define the number of rounds in practice and main stages.  
- **`totalRounds`** – Tracks the total number of rounds (initially set to practice rounds).  
- **`points`** – Tracks the player's current points.  
- **`currentStage`** – Tracks the current stage of the game (e.g., `intake`, `welcome`, `instructions`, `practiceStage1`, etc.).  

### Results Tracking
- **`results`** – An array storing the outcome of each round, including stage, choice, reward, and points.  

### Game Control
- **`keyInputAllowed`** – A flag to control whether keyboard input is allowed at any given moment.  

### Rewards
The game includes different types of rewards (e.g., gems or dirt). Each reward has associated points, an image, and a message.  

### Stage Probability  
- **`stage1Probability`** – The probability associated with outcomes in stage 1.  
- **`stage2Options`** – An object containing different probability settings for stage 2, based on choices (`A`, `B`, `C`, or `D`).  

### Intertrial Intervals  
Variables used to set the intervals between trials:  
- **`intertrialInterval1`**  
- **`intertrialInterval2`**  


## Game Flow
* Stages & Rounds: The game progresses through different stages, such as "intake," "welcome," and various instruction screens. The main gameplay involves practice and main stages where the player makes choices and earns rewards.

* Rewards System: The code includes different reward scenarios:

* Game Setting 1: Players can either find a gem (+100 points) or dirt (0 points).

* Game Setting 2 (commented out in the code): Players can find different types of gems (e.g., sapphire, ruby).

* Likelihoods in Stage 2: In stage 2, the player's choices (A, B, C, or D) influence the likelihood of different outcomes. The stage2Options object defines these likelihoods using arrays of probabilities.

## Getting Started
To get started with the task_spaceships-aliens_twostep project, you need to clone the repository from GitHub to your local machine. 
Open your terminal and run the following command to clone the repository:
git clone https://github.com/emberlzhang/task_spaceships-aliens_twostep.gi

Once the cloning process is complete, navigate into the project directory:
cd /{YOUR_FOLDER_PATH_HERE/task_spaceships-aliens_twostep
Tip: The folder path depends on where you downloaded the folder. An example of an appropriate cd command with folder path might be:
cd /Documents/Sinai_Projects/Code/task_spaceships-aliens_twostep


## How to Modify the Code
Below are examples of common things you might want to change in the codebase. If you get stuck, copy the experiment.ts file into ChatGPT and your desired change for suggestions.
### Changing Rounds
If you want to change the number of practice or main rounds, modify the practiceRounds and mainRounds variables.

let practiceRounds: number = 5;  // Change to 5 practice rounds
let mainRounds: number = 100;   // Change to 100 main rounds

### Adding/Removing Stages
To add a new stage, update the currentStage variable and add logic for the new stage. For example:

let currentStage: string = "newStage"; // Add your new stage here

### Changing Rewards
You can modify the rewards by changing the values in the REWARD_1 and REWARD_2 constants.

const REWARD_1 = { points: 200, image: "new-reward-image", message: "You found a treasure chest (+200 points)!" };

### Adjusting Probabilities
To modify the probabilities in stage 2, update the stage2Options object. For example, to make option "A" more likely to result in a positive outcome:

stage2Options["A"].likelihoods = [0.9, 0.9, 0.9, 0.9, 0.9]; // Increase the likelihood of a positive outcome

### Changing the Stage Order
If you want to change the order in which stages appear, simply modify the currentStage sequence. For instance, if you want "practiceStage1" to come before "instructions1":

let currentStage: string = "practiceStage1"; // Set this before "instructions1"

### Adding a New Reward
Let's say you want to add a new reward that gives the player 150 points for finding a special item. You would update the code like this:
const REWARD_3 = { points: 150, image: "reward-img-special", message: "You found a special item (+150 points)!" };
This will create a new reward with an image and message. You can then add logic to determine when the player receives this reward.

## Using Git for Version Control

Publishing (“Pushing”) Changes:

After making changes to the code, add your changes to be committed:
git add .

Commit your changes with a descriptive message:
git commit -m "Your descriptive commit message here"

Push your changes to the remote repository:
git push origin main
Handling Merge Conflicts:
If there are merge conflicts when pulling the latest changes from the repository, first pull the changes:
git pull origin main

Resolve any conflicts that arise. Git will mark the conflicting sections in the affected files. Edit these files to resolve conflicts, then add and commit the resolved files:
git add <resolved-file>
git commit -m "Resolved merge conflict in <filename>"

Tip: If merging conflicts arise and are difficult to solve through the terminal, consider downloading [Github Desktop](https://desktop.github.com/download/) for an easier time. 

Finally, push the resolved changes back to the repository:
git push origin main

## Running a Local Server for Development
To test the application locally, you need to run a local server. In Google Chrome (or your chosen web browser), go to: 
file:///[YOUR-PROJECT-CODE-FOLDER-PATH]/task_spaceships-aliens_twostep/index.html
For example:
file:///Users/ember/Documents/Sinai_Projects/Code/task_spaceships-aliens_twostep/index.html
Note: The bolded part needs to be the same as the name of your project folder on your computer, so if you have renamed it, you need to rename it here. 

Run “tsc” Before Publishing Changes Made to experiment.TS
Before pushing any changes, you need to compile experiment.ts, a TypeScript file. Because the web browser only reads javascript files, changes to experiment.ts need to be reflected in the experiment.js file in order for the app to run. It is essential to compile any changes you made to the experiment.ts file before pushing changes to the repo. 

Note: The experiment code is written in TypeScript–a modified form of Javascript–because it utilizes the modern software development best practice of specifying object types in Javascript code, which is not possible in regular Javascript. The practice of naming object types (naming a string as “str”, an integer as “int”, a decimal as “float”, an array as “list”, etc….) helps to prevent unwanted errors from occurring as an application gets more complex.

Run the following command in terminal to update any changes made to experiment.ts file:
tsc

If there are any errors in compiling, don’t panic! The errors can usually be resolved by copy/pasting the errors into ChatGPT or another LLM. Any errors encountered here are usually basic (e.g. syntax errors) and readily solvable. 

## Deploying Your Project using Render

To launch your experiment online, follow these steps to deploy your application on [[Render](https://render.com/)](https://render.com/).

### 1. **Prepare Your Repository**
Ensure the application has the following Flask files:
- `app.py` (or your main Flask file)
- `requirements.txt` (listing all dependencies)
- Any additional required files (e.g., `templates/`, `static/`)

### 2. **Push to GitHub**
If your code is not already in a GitHub repository, initialize one and push your changes:
```sh
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

### 3. **Create a New Web Service on Render**
1. Go to [[Render Dashboard](https://dashboard.render.com/)](https://dashboard.render.com/).
2. Click **New Web Service**.
3. Connect your GitHub repository.
4. Select your branch (usually `main`).

### 4. **Set Environment Variables**
1. Go to the **Environment Variables** section.
2. Add the following variable:
   ```plaintext
   Key: FLASK_ENV
   Value: production
   ```

### 5. **Configure Build and Start Commands**
- **Build Command:**
  ```sh
  pip install -r requirements.txt
  ```
- **Start Command:**
  ```sh
  python app.py
  ```

### 6. **Ensure Flask Binds to the Correct Host and Port**
Modify `app.py` to use the `PORT` environment variable:
```python
import os

if __name__ == "__main__":
    port = int(os.environ.get("PORT", 10000))  # Use Render's assigned port
    app.run(host="0.0.0.0", port=port, debug=False)
```

### 7. **Deploy and Test**
- Click **Deploy** on Render.
- Wait for the deployment to complete.
- Once deployed, visit the provided URL to test your Flask app.

### 8. **Troubleshooting**
If deployment fails, check:
- Render’s **logs** for errors.
- The correct **host and port binding** in `app.py`.
- That **all dependencies** are listed in `requirements.txt`.


## Managing Deployment with Render
The project is deployed on Render, a platform for web application deployments. On Render, you can view the deployment status, manage environments, and access deployment logs. In case of deployment issues or to redeploy manually, you can use the dashboard options available for your project. Typically, you should not need to interact with the Render dashboard frequently. 

## Final Notes
This code is designed to be flexible, allowing researchers to modify stages, rewards, rounds, and probabilities easily. Experiment with the variables and logic to customize the game to your needs. Always test changes thoroughly to ensure the game runs smoothly.