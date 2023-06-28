CMORization is the act of reformatting data (mostly observational data, since model data are CMIP, thus already CMORized) to create a CMOR-compliant copy. This is necessary to use ESMValTool which is based on that standard. [CMOR standards are a data reference syntax (DRS)](https://wcrp-cmip.github.io/WGCM_Infrastructure_Panel/Papers/CMIP6_global_attributes_filenames_CVs_v6.2.7.pdf). It defines the file naming rules, variable names, units, coordinate information, etc. as well as the tree directory structure.

# Downloading auxiliary data (observations or reanalysis)

If the documentation of a recipe has a section with ‘Observations and reformat scripts’, there is ROWOBS data required for the recipe. In order to download the mentioned dataset we have to update (or create) the .netrc file with the connection information to the appropriate server. This requires the information of the server, login and password. The information on the server can be accessed [here](https://github.com/ESMValGroup/ESMValTool/blob/main/esmvaltool/cmorizers/data/cmor_config/): 
Search in this directory for the dataset name mentioned in the recipe documentation. The dataset_name.yml file contains the server url. Open the server website to get the login information. 
Insert this line with the configured server, login, and password into the .netrc file (if not yet created, create one in the $HOME directory on Scylla):
```
machine anon-ftp.ceda.ac.uk login anonymous password yourname@cerfacs.fr
```
To download the native data run the following command (use the name of the dataset defined in the recipe documentation):
```
esmvaltool data download  --config_file ~/.esmvaltool/config-user_atCERFACS.yml name_of_dataset
```
The data should now be stored according to the path defined in config-user.yml (download_dir) and config-developer.yml (OBS, OBS6, native, …).