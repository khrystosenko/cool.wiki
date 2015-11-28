## Deploying on Windows

### Development
#### Install things
1. Install Python2.7
2. Install MySQL (can be part of WAMP)
3. Node server

#### Clone Project
`git clone git@github.com:khrystosenko/cool.git`

#### Install Python Packages
1. `cd` to project root
2. Execute following command: `pip install -r requirements.txt --allow-external mysql-connector-python`

#### Setup database
1. `cd` to project_root/db/roomit/
2. `mysql -u <your_username> -p<your_password>`
3. Execute following mysql commands:
    - `create database roomit;`
    - `source CREATE_DB.sql;`

#### Configuring roomit
1. `cd` to project_root/www
2. Create `local_settings.py` with following content:

```python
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

Don't forget to change `<mysql_...>` to your data.

#### Propagating database
1. `cd` to `project_root/src/python/roomit/bin`
2. Open src/python/roomit/bin/twitch_getter.py in editor.
3. Uncomment lines 6, 8, 9, 15
4. Execute following command: python -W ignore twitch_getter.py


#### Applying database changes
Time to time database structure may change, to apply latest change execute `CHANGE_LOG_X_X.sql` from db directory.