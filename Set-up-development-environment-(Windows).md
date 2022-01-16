##  Local development environment
first follow the below YouTube link to setup your environment.

Video guide [https://www.youtube.com/watch?v=eD12tbz6BC4](https://www.youtube.com/watch?v=eD12tbz6BC4)

### Install python 
Download latest python version (>3.8, 3.8 is recommended [link](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe)) and run exe. [Python EXE](https://www.python.org/downloads/windows/)

After installation open CMD and run `python`

Then it will applier installed python version and execute python cmd

type `exit` and exit from python interpreter

Reference: [https://phoenixnap.com/kb/how-to-install-python-3-windows](https://phoenixnap.com/kb/how-to-install-python-3-windows)

    
### Pip install 
Open CMD and run bellow 

`python -m pip install --upgrade pip`

`python -m pip install `

Reference : [https://www.liquidweb.com/kb/install-pip-windows/](https://www.liquidweb.com/kb/install-pip-windows/)


### IDE (pyCHARM)
Download pyCharm community version and install 

Reference : [https://www.jetbrains.com/pycharm/download/#section=windows](https://www.jetbrains.com/pycharm/download/#section=windows)


Press `Ctrl+Alt+S` to open the IDE settings and select Plugins.


From menu select plugin and search "Odoo", then it will appear 3 modules , you can install 3 of them.


### Install PostgreSQL and PgAdmin
Download latest version and install 

[https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)

After install create user odoo15 and database named odoo15 use password also as odoo15.
Then Assign new user to DB

### Install Nodejs 
Download and install nodejs.[https://nodejs.org/en/download/](https://nodejs.org/en/download/)

Install rtlcss:

`C:\> npm install -g rtlcss`

Edit the System Environment’s variable PATH to add the folder where rtlcss.cmd is located (typically: C:\Users\<user>\AppData\Roaming\npm\).


###Setup Oddo15 
Downloads community version from git 

`C:\> git clone https://github.com/odoo/odoo.git`

Move to downloaded odoo folder

`C:\> cd odoo/`

Prepare Wheel to install requirements 

`C:\odoo> pip install setuptools wheel`

Install requirements Pip 

`C:\odoo> pip install -r requirements.txt`

### Running Odoo 
move to odoo folder

`C:\> cd odoo/`

Running with DB 

`C:\odoo> python odoo-bin -r odoo15 -w odoo15  -d odoo15 -i base` 

If above command running without error you can access  http://localhost:8069/ ,(admin/admin).

Next time you can run wwithout `-i base`

`C:\odoo> python odoo-bin -r odoo15 -w odoo15  -d odoo15 `












