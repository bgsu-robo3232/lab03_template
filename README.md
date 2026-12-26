# Lab 1: GitHub, VS Code, and Your First ROS 2 Package

**ROBO 3232** | Due date: see Canvas

This repository is your own private copy of Lab 1. Do all your work here. Pushing to GitHub is how you submit.

## Goal

Write a small Python program, build your first ROS 2 package, and submit both with Git.

## What is in this repository

| Item | What to do with it |
|---|---|
| `README.md` | Read it |
| `src/` | Create your ROS 2 package here in Part B |
| `ANSWERS.md` | Fill in |
| `AI_USE.md` | Fill in |
| `.gitignore` | Leave as is. It keeps build files out of GitHub |

## Part A: Your first commit

1. Clone this repository to your computer: click **Code**, choose **HTTPS**, copy the address, then run the commands below with your own address and repository name.

   ```bash
   cd ~
   git clone PASTE-YOUR-ADDRESS-HERE
   cd YOUR-REPOSITORY-NAME
   code .
   ```

2. Tell Git who you are:

   ```bash
   git config user.name "Your Name"
   git config user.email "your-email@example.com"
   ```

3. Create a file named `hello.py` that prints exactly this:

   ```
   Hello, robot!
   ```

4. Run it with `python3 hello.py`.
5. Submit it:

   ```bash
   git add hello.py
   git commit -m "Add hello program"
   git push
   ```

**Checkpoint:** refresh this page on GitHub. You should see `hello.py`.

## Part B: Your first ROS 2 package

1. From your repository folder, create a package:

   ```bash
   source /opt/ros/jazzy/setup.bash
   cd src
   ros2 pkg create --build-type ament_python --node-name hello_node my_first_package
   cd ..
   ```

2. Build it, load it, and run it:

   ```bash
   colcon build
   source install/setup.bash
   ros2 run my_first_package hello_node
   ```

3. Open `src/my_first_package/my_first_package/hello_node.py` in VS Code. Change the message so it includes your name.
4. Build and run it again. Take a screenshot of the new message.
5. Submit your work:

   ```bash
   git add src
   git commit -m "Add first ROS 2 package"
   git push
   ```

**Checkpoint:** you should see `src/my_first_package` on GitHub, but no `build`, `install`, or `log` folders.

## Part C: Finish up

Fill in `ANSWERS.md` and `AI_USE.md`, then submit them:

```bash
git add ANSWERS.md AI_USE.md
git commit -m "Complete answers and AI use"
git push
```

## Before you finish

- [ ] `hello.py` prints `Hello, robot!`
- [ ] `hello_node` prints a message with my name
- [ ] `ANSWERS.md` and `AI_USE.md` are filled in
- [ ] Everything appears on GitHub
- [ ] My screenshot is uploaded to Canvas

## Grading (10 points)

| Item | Points |
|---|---|
| `hello.py` runs and prints the correct message | 2 |
| ROS 2 package builds and prints my own message | 3 |
| At least three commits with clear messages | 1 |
| `ANSWERS.md` is complete and in my own words | 3 |
| `AI_USE.md` is complete | 1 |

Stuck? See the common problems table in the Module 1 page of `course-materials`.
