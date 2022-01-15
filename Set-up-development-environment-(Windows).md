##  Local development environment
first follow the below YouTube link to setup your environment.

Video guide [https://www.youtube.com/watch?v=eD12tbz6BC4](https://www.youtube.com/watch?v=eD12tbz6BC4)

### Install python 
Download latest python version (>3.8) and run exe. [Python EXE](https://www.python.org/downloads/windows/)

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

### Install PostgreSQL and PgAdmin
Download latest version and install 

[https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)

After install create user oddo15 and database named odoo15

### Install Nodejs 
Download and install nodejs.[https://nodejs.org/en/download/](https://nodejs.org/en/download/)

Install rtlcss:

`C:\> npm install -g rtlcss`

Edit the System Environment’s variable PATH to add the folder where rtlcss.cmd is located (typically: C:\Users\<user>\AppData\Roaming\npm\).


###Setup Oddo15 
Downloads community version from git 

`C:\> git clone https://github.com/odoo/odoo.git`

Move to downloaded odoo folder

`C:\> cd \oddo`

Prepare Wheel to install requirements 

`C:\> pip install setuptools wheel`

Install requirements Pip 

`C:\> pip install -r requirements.txt`

### Running Odoo 
move to odoo folder

`C:\> cd odoo/`

Running with DB 

`C:\> python odoo-bin -r oddo15 -w odoo15  -d odoo15 -i base` 










