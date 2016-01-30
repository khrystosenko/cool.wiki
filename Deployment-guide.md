### Development
#### Install things
1. Python2.7
2. MySQL (can be part of WAMP)
3. Node server

#### Clone Project
1. `git clone git@github.com:khrystosenko/cool.git`
2. `git clone git@github.com:khrystosenko/linky.git`

#### Install Python Packages
1. `cd` to project root `cd cool`
2. Execute following command: `pip install -r requirements.txt --allow-external mysql-connector-python`

#### Launch config builder (now available on `your_room` branch ONLY)
1. http://stackoverflow.com/questions/27394426/python-pip-install-mysql-connector-python-2-0-1-fails/34763383#34763383
2. In the project root launch following command: `python bin/install.py etc/variables.ini` (you can launch it with `-s` option, then variables with default values will be skipped)
3. This will generate config files and scripts.

#### Setup database
1. `cd` to `<project_root>/db/roomit/`
2. `mysql -u <your_username> -p<your_password>`
3. Execute following mysql commands:
    - `CREATE DATABASE roomit CHARACTER SET utf8 COLLATE utf8_bin;`
    - `use roomit;`
    - `source CREATE_DB.sql;`
    - `source INSERT_DATA.sql;`

#### Configuring roomit 
`cd` to `<project_root>/www` and

Create `local_settings.py` with following content (if on `your_room` branch):

```python
DJANGO_DEV_SERVER = True

CONFIG_INI = '<project_root>/etc/config.ini'
```

Create `local_settings.py` with following content (if on `master` branch):
```
DJANGO_DEV_SERVER = True

DBS = {
    'roomit': {
        'user': '<mysql_username>',
        'password': '<mysql_password>',
        'host': '<mysql_host>',
        'port': '<mysql_port>',
        'database': 'roomit',
        'raise_on_warnings': True
    }
}

STATIC_PAGES_XML = '<path_to_static_pages.xml>'
```

#### Propagating database
##### Under linux
1. Execute `project_root/bin/twitch_getter.sh` or/and `project_root/bin/azubu_getter.sh` or/and `project_root/bin/hitbox_getter.sh`

##### Under windows
1. `cd` to `project_root/src/python/roomit/bin`
2. Open src/python/roomit/bin/twitch_getter.py in editor.
3. Uncomment lines 6, 8, 9, 15
4. Repeat steps 2 and 3 for `azubu_getter.py` and `hitbox_getter.py` if needed.
5. Execute following command: `python -W ignore twitch_getter.py` or/and `python -W ignore azubu_getter.py` or/and `python -W ignore hitbox_getter.py`


#### Applying database changes
Time to time database structure may change, to apply latest change execute `CHANGE_LOG_X_X.sql` from db directory.