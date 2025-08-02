### How to install SANDI

There are three ways to install and use SANDI, we recommend using option 3:
1. *Users can choose to download the full code and run the ‘main’ file from GitHub*. This is the most up-to-date version, but it might still contain several bugs and errors and hasn't been approved for release yet.
2. *Users can download the executable in the 'tags' section of the repository.* This is a self-contained software, the easiest option for users with no experience in coding but is only compatible with Windows systems and is the least frequently updated of the three options. To run it after download, simply run the exe file. **The latest available version of the software as executable is the very first alpha release.**
3. *Users can choose to work with the sandi package referenced in PyPI*. This is the **easiest and most reliable option**, it contains the latest approved updates of the software and can simply be installed with the few following steps (provided that Anaconda or Miniconda is already installed on the user's computer) :
- download the environment_user.yml file
- open the miniconda/anaconda prompt and type the following lines **to install the package**:
<pre lang="markdown"> 
  # Navigate to the folder where your .yml file is located 
  cd directory/of/your/yml-file 
  # Create the environment 
  conda env create -f environment_user.yml 
</pre> 

### How to run SANDI
- open the miniconda/anaconda prompt and type the following lines **to run the package after installation**:

<pre lang="markdown"> 
  # Activate the environment
  conda activate sandi_env 
  # Run the package 
  python -m sandi 
</pre>

### How to update SANDI
- open the miniconda/anaconda prompt and type the following lines **to update the package after installation** in order to have the latest available version:

<pre lang="markdown"> 
  # Activate the environment
  conda activate sandi_env 
  # Check the version of the package that is installed
  pip show sandi
  # Upgrade if necessary
  python -m pip install --upgrade sandi
</pre>

*If you encounter any problem with the installation and/or use of SANDI on your computer, please make an issue on the repository so we can help you resolve it.*