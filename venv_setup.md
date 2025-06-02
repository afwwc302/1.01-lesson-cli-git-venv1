# Setting Up a Virtual Environment with `venv`

## What is a Virtual Environment and why are we doing this?

* What is a virtual environment?
    * A virtual environment is an isolated workspace where you can install Python libraries and dependencies without affecting other installations or projects.

    * Think of as its own sandbox, each project gets its own space to run specific versions of Python libraries.

* Why do we want to use them?
    * Helps with dependencies! Different libraries are getting updated at different times. Sometimes an updated version of a library will not be compatible with an older version of a library it used to use. By using a virtual environment, you can avoid these kinds of issues.
    * Reproducibility! By sharing the libraries and their versions for your projects, it can make your projects reproducible and easier to collaborate.
    * Organizaion! It is a nicer, cleaner way of organizing your projects

---

# **Windows people make sure you have GitBash**

---

## Create a dedicated folder in your root directory for your environments

```bash
cd ~
mkdir venvs
```

## 1. Create a Virtual Environment
Navigate to your project directory and run:

```bash
python3 -m venv myenv
```

Replace `myenv` with your preferred environment name.

---

## 2. Activate the Virtual Environment

### Windows (cmd or PowerShell)
```powershell

myenv\Scripts\activate
```
^ change this to gitbash

### Mac/Linux (bash/zsh)
```bash
source myenv/bin/activate
```

Once activated, you should see `(myenv)` in your terminal prompt.

---

## 3. Install Dependencies from `requirements.txt`
Ensure your virtual environment is activated, then install dependencies with:

```bash
pip install -r requirements.txt
```

This will install all packages listed in the `requirements.txt` file.

---

## 4. Deactivate the Virtual Environment
To exit the virtual environment, simply run:

```bash
deactivate
```

This will return you to the system’s default Python environment.

---

## 5. Reactivating the Virtual Environment
If you need to use the virtual environment again, navigate to your project directory and run the activation command for your OS (from Step 2).

---

Now you're all set with a Python virtual environment using `venv`! 🚀

## To see what libraries are installed in the enviornment run

```bash
pip list
```

And you should see the output of the libraries and their versions

---

## Export your environment

Typically you'll see a `requirements.txt` file. This will list the libraries and their versions used in an environment. 

You can export this as a text file with:

```bash
pip freeze > requirements.txt
```

This will create the text file in your current directory.

--- 

Since we're suggesting you create all your environments in your root directory, you can see which ones are there by running the following in your terminal/git bash

```bash
ls ~/venvs/
```

And you'll see all the virtual environments that you've created.
