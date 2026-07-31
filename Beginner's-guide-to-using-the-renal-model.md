This guide is written for people with little or no programming experience. If you've never used Python, Git or the Terminal before, don't worry - you only need to follow the steps below.

---

# Software requirements

## Essential

You will need **Python**.

There are many different ways of installing Python, and it would be impossible to provide instructions for every option.

We recommend installing **uv** because it automatically manages Python for you and generally makes installation much simpler.

* Install **uv**: https://docs.astral.sh/uv

If you install **uv**, **you do not need to install Python separately**.

---

## Recommended

These programs are helpful but optional.

### Git

https://git-scm.com/install

Git makes it easy to download the model and keep it up to date when new versions are released.

If you do not install Git, you can still download the model as a ZIP file (described below).

---

# Opening the Terminal

The Terminal is a program that lets you type commands into your computer.

### Windows

1. Press the **Windows** key.
2. Type **Terminal**.
3. Open **Windows Terminal**.

If you don't have Windows Terminal, search for **Command Prompt** instead.

### Mac

1. Press **⌘ Command + Space**.
2. Type **Terminal**.
3. Press Enter.

A window with a blinking cursor should appear.

We recommend "pinning" this to your dock/taskbar once you find it, since you'll need it again.

---

# 1. Download the code

It is really important that we avoid storing the code inside OneDrive, Dropbox or other cloud-synchronised folders, as these can occasionally cause problems. Try using your Desktop or Download folders instead.

## Option A (recommended): Using Git

1. Open your terminal.
2. Navigate to your Desktop or Downloads by typing `cd Desktop` or `cd Downloads` and pressing Enter.
3. Download the code using Git by pasting the code below into your terminal and pressing Enter.

```text
git clone https://github.com/The-Strategy-Unit/renal-capacity-model.git
```

This downloads the project into a new folder called **renal-capacity-model** in your Desktop or Downloads, depending on what you used above.

4. Then move into that folder:

```text
cd renal-capacity-model
```

You should now be inside the project folder.

Note: `cd` means "change directory" — it's how you move between folders in the terminal. If this command doesn't work, you can check where you currently are by typing `pwd`, which prints your current folder (this works on both Mac and Windows PowerShell).

---

## Option B: Without Git

⚠️ Downloading via ZIP means you won't automatically get updates to the model later — you'd need to repeat this process to get the newest version. Using Git is preferred if you're comfortable with the steps above.

1. Visit https://github.com/The-Strategy-Unit/renal-capacity-model
2. Click the green **Code** button.
3. Choose **Download ZIP**.
4. Extract the ZIP file.
5. Move the extracted folder somewhere easy to find and NOT cloud synced. We recommend your Downloads or Desktop folders.
6. Open the Terminal and navigate into that folder.

For example:

```text
cd Desktop
cd renal-capacity-model
```

---

# 2. Check you are in the right folder

Before installing, it is worth checking you are inside the project folder.

Windows: type `dir`
Mac: type `ls`

and press Enter. You should see files such as

```text
README.md
pyproject.toml
```

If you **do not** see `pyproject.toml`, you are in the wrong folder.

This is the most common reason for the error

```text
ERROR: Directory '.' is not installable.
Neither 'setup.py' nor 'pyproject.toml' found.
```

Go back and make sure you have changed into the **renal-capacity-model** folder before running the installation command.

---

# 3. Install the model

Installing the model tells Python about all of the extra software that the model needs. This step may take several minutes. The first installation can easily take **10–15 minutes**, especially on a Mac, while Python and other packages are downloaded. Do **not** close the Terminal while it is working.  If the Terminal is printing messages or downloading files, the installation is still running.

---

## Using plain Python

Inside the project folder, run

```text
pip install .
```

or, if that does not work,

```text
python -m pip install .
```

Wait until you see a message indicating the installation completed successfully.

---

## Using uv (recommended)

Inside the project folder, run

```text
uv sync
```

This creates a Python environment and installs everything automatically. This may take several minutes.

---
# 4. Testing the model works with the sample Fictional Region

## Plain python

```
python -m renal_capacity_model.main --input_filepath 'data/Renal_Modelling_Input_File - Fictional Region.xlsx'
```

## uv (recommended)

```
uv run -m renal_capacity_model.main --input_filepath 'data/Renal_Modelling_Input_File - Fictional Region.xlsx'
```

---

# Common questions

## "Has the installation started?"

Sometimes it can look like nothing is happening.  If the Terminal is printing text or downloading packages, the installation is still running. Some installations take over 10 minutes. Please be patient before assuming something has gone wrong.

---

## "The installation finished almost immediately."

That is completely normal if everything was already installed on your computer.

---

## I get a Neither 'setup.py' nor 'pyproject.toml' found error

```text
ERROR: Directory '.' is not installable.
Neither 'setup.py' nor 'pyproject.toml' found.
```

This almost always means you are **not inside the project folder**.

Mac: run `ls` in the terminal
Windows: run `dir` in the terminal

If you cannot see a file called `pyproject.toml`, you need to change into the project folder first.

---

## Git says it isn't recognised

If you see `'git' is not recognised...` then Git is either not installed or Windows needs restarting after installation.

Either:

* install Git and restart your computer, or
* download the ZIP file from GitHub instead.

---

## I can't find the Terminal

Search your computer for:

* **Windows Terminal** or **Command Prompt** (Windows)
* **Terminal** (Mac)

---

## I'm still stuck

If something isn't working, check these first:

- Is your terminal open and did you find it using the steps in "Finding your terminal"?
- Have you `cd`-ed into the `renal-capacity-model` folder (not just your Desktop)?
- Does typing `ls` (Mac) or `dir` (Windows) show a `pyproject.toml` file? If not, you're in the wrong folder.
- If using `uv`, have you waited long enough on the first run? (Up to 15 minutes with little visible output is normal.)
- Is your `renal-capacity-model` folder on your Desktop (not in a OneDrive/SharePoint-synced folder)?

If you ask for help, it is very useful to include:

* whether you are using Windows or Mac
* the command you typed
* the complete error message (a screenshot is fine)
* a screenshot of your Terminal window

## Troubleshooting checklist

