# Installing HarpIA Interaction

### Development environments

Please use the [HarpIA Survey](../../HarpIA_Survey) repository.

### Production and test environments 

1. Install the [HarpIA Ajax](../../moodle-local_harpiaajax) plugin.
2. Upload the plugin to the server by using one of these methods:<br>
   - **Method _a_: upload from the web interface.** This method only works if the web server's user (e.g. `www-data`) can write on the `mod/data/field/` subdirectory of Moodle (often `/var/www/html/mod/data/field/`). <br>
     ⤷ Download this repository as ZIP. On your Moodle instance, log in as an administrator and go to _Site Administration_ > _Plugins_ > _Install plugins_. Click _Choose a file_, _Upload a file_, and select the ZIP file containing the plugin. Click _Upload this file_ and _Install plugin from the ZIP file_. Then, click _Continue_ and _Continue_.  
    - **Method _b_: manual installation.** This method only works if you have access to a shell on the server where Moodle is running.<br>
      ⤷ Obtain the contents of this repository by downloading it as ZIP or cloning it with Git. Create the directory `harpiainteraction/` under the `mod/data/field/` subdirectory of Moodle (the path will usually be `/var/www/html/mod/data/field/harpiainteraction/`) and move the contents of this repository to the newly created directory. 
3. _(Optional)_ Copy the icon at `pix/harpiainteraction.svg` to the `mod/data/pix/field/` directory (e.g. by opening a shell in the Moodle root, usually `/var/www/html/`, and running `cp mod/data/field/harpiainteraction/pix/harpiainteraction.svg mod/data/pix/field/`). If this step is skipped, the icon of the HarpIA Interaction field will be missing.
4. On the web interface as an administrator, click _Continue_, _Upgrade Moodle database now_ and _Continue_. 
