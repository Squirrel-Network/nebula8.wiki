## Getting Started
There are two ways to install Nebula: with Docker and without.

### Without Docker
#### Requirements:
- python 3.7+
- MariaDB or MySQL
- pip

### Installation With Linux:
- Clone the repository `git clone https://github.com/Squirrel-Network/nebula8.git`
- Create the virtual environment `python3 -m venv env`
- Activate the environment `source env/bin/activate`
- Install requirements `pip install -r requirements.txt`
- Create Database (https://github.com/Squirrel-Network/Nebula_Database/blob/main/nebula.sql)
- Create .env File
#### .ENV EXAMPLE:

TOKEN = 'YOURTOKEN'
<br>
MYSQL_HOST = 'localhost'
<br>
MYSQL_PORT = 3306
<br>
MYSQL_USER = 'foo'
<br>
MYSQL_PASSWORD = 'bar'
<br>
MYSQL_DBNAME = 'nebula'
<br>
TG_DEFAULT_WELCOME = 'Welcome {} to the {} group'
<br>
TG_DEFAULT_RULES = 'https://github.com/Squirrel-Network/GroupRules'
<br>
TG_DEFAULT_LOG_CHANNEL = -100123456789
<br>
TG_DEFAULT_STAFF_GROUP = -100123456789
<br>
OPENWEATHER_TOKEN = 'YOURTOKEN'


- Start with the command `python3 main.py`


***


### With Docker
#### WIP


***

### With Docker + Portainer + Swarm
#### WIP