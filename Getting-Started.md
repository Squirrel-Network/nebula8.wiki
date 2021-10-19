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
- Create Database (wip)
- Create .env File
ENV EXAMPLE:
`# BOT SETTINGS`
`TOKEN = 'YOURTOKEN'`
`# DATABASE SETTINGS`
`MYSQL_HOST = 'localhost'`
`MYSQL_PORT = 3306`
`MYSQL_USER = 'foo'`
`MYSQL_PASSWORD = 'bar'`
`MYSQL_DBNAME = 'nebula'`
`# TELEGRAM SETTINGS`
`TG_DEFAULT_WELCOME = 'Welcome {} to the {} group'`
`TG_DEFAULT_RULES = 'https://github.com/Squirrel-Network/GroupRules'`
`TG_DEFAULT_LOG_CHANNEL = -100123456789`
`TG_DEFAULT_STAFF_GROUP = -100123456789`

- Start with the command `python3 main.py`

### With Docker
#### WIP

### With Docker + Portainer + Swarm
#### WIP