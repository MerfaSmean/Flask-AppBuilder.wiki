Welcome to the github wiki for this fork of Flask-AppBuilder!

These notes are being added to with each new section above the previous (-> zero will be found at the bottom of the page).

Summary of the sections:

- [0 - System context and getting started](#0)
- [1 - Ended at 46 failed tests, 105 passed](#1)


# 1.
(see below for previous notes, including system context at ## 0.1 )

try running the tests dir with nosetest via IDE instead of docker/tox

## 1.1 first nose run

on first run this way, quickly (8sec) arrived at `Tests failed: 148, passed: 3` due to `SQLALCHEMY_DATABASE_URI` fail

edit line 3 of **flask_appbuilder/tests/config_api.py** :
```python
SQLALCHEMY_DATABASE_URI = "sqlite:///:memory:"  # os.environ.get("SQLALCHEMY_DATABASE_URI")
```
then run nosetests again...

## 1.2 lots fail on .assertEqual(rv.status_code, 200)

In progress of running the test, but can see that so far the only passing tests are things that look for failure.  

There are lots that are failing because wrong status code... e.g:

`REST Api: Test auth login CSRF`  -> `Exception:  :: 401 != 200`
`REST Api: Test auth base limited authorization` -> `Exception:  :: 422 != 200`
`REST Api: Test safe decorator 500` -> `Exception:  :: 422 != 500`

- _maybe the use of in-memory db is the problem . . ._

At end of run, `Tests failed: 124, passed: 27` (22 m 30 s 775 ms)

**output saved as both html and xml** - for haibt forming, I don't think this will be usefull, compared to the next run...

## 1.3 with sqlite:///test.db
-> line 3 of **flask_appbuilder/tests/config_api.py** is now:
```python
SQLALCHEMY_DATABASE_URI = "sqlite:///test.db"  # os.environ.get("SQLALCHEMY_DATABASE_URI")
```

So far, run is at 14 failed and 51 passed of 151 tests... 
maybe next run actually set the environment variable instead of editing the config.py !

Ended at 46 failed tests, 105 passed.  
Exported results to both xml and html with 'Test Results - dev 1_3' in filename.

------
# 0.
January 2021

In my first attempt to run the Flask-AppBuilder tests successfully, in a clone of this fork, had many issues - eventually I decided to start over and am this time making these notes along the way.

## 0.1 System context

Running with Raspberry Pi OS on Raspberry Pi 4 (8gb).

In the following I will often dump text from terminal like this:

```
pi@rpi4b:~ $ uname -m
armv7l
```

Because Ras Pi, PyCharm Professional Edition needed a couple tweaks (relating to libpty.so and fsnotifier-armv7l) to get it working. these seem fine.

## 0.2 Docker and docker-compose 
are both installed:
```
pi@rpi4b:~ $ docker -v
Docker version 20.10.2, build 2291f61
pi@rpi4b:~ $ docker-compose -v
docker-compose version 1.27.4, build unknown
```
### 0.2.1 Install notes for docker

https://docs.docker.com/engine/install/debian/#install-using-the-convenience-script

```
pi@rpi4b:~ $ which pip3
/usr/bin/pip3
pi@rpi4b:~ $ sudo pip3 install docker-compose
```


## 0.3 Getting started

This fork repo was cloned via PyCharm to a new project in the IDE, and a **venv** for it is activated and `pip install -r requirements.txt -r requirements-dev.txt` has been done on it.

Following advice in CONTRIBUTING.rst, there are two steps for to "verify that all tests are green" (1: docker-compose; 2: tox)

### 0.3.1 First error: .env
.env was not found, so created it to proceed:
```
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ docker-compose up -d
ERROR: Couldn't find env file: /home/pi/PycharmProjects/Flask-AppBuilder/.env
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ touch .env
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ docker-compose up -d
Recreating fab-postgres ... done

```

### 0.3.2 tox first run

```
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ tox -e postgres
GLOB sdist-make: /home/pi/PycharmProjects/Flask-AppBuilder/setup.py
postgres create: /home/pi/PycharmProjects/Flask-AppBuilder/.tox/postgres
postgres installdeps: -rrequirements.txt, -rrequirements-dev.txt
postgres inst: /home/pi/PycharmProjects/Flask-AppBuilder/.tox/.tmp/package/1/Flask-AppBuilder-3.1.1.zip
postgres installed: apispec==3.3.0,appdirs==1.4.4,attrs==19.1.0,Babel==2.6.0,black==19.3b0,Click==7.0,colorama==0.4.1,coverage==4.5.3,defusedxml==0.5.0,distlib==0.3.1,dnspython==1.16.0,email-validator==1.0.5,filelock==3.0.12,flake8==3.6.0,flake8-import-order==0.18,Flask==1.1.1,Flask-AppBuilder @ file:///home/pi/PycharmProjects/Flask-AppBuilder/.tox/.tmp/package/1/Flask-AppBuilder-3.1.1.zip,Flask-Babel==1.0.0,Flask-JWT-Extended==3.18.0,Flask-Login==0.4.1,Flask-OpenID==1.2.5,Flask-SQLAlchemy==2.4.0,Flask-WTF==0.14.2,funcparserlib==0.3.6,idna==2.9,importlib-metadata==3.3.0,itsdangerous==1.1.0,Jinja2==2.10.1,jmespath==0.9.5,jsonschema==3.0.1,MarkupSafe==1.1.1,marshmallow==3.5.1,marshmallow-enum==1.5.1,marshmallow-sqlalchemy==0.23.0,mccabe==0.6.1,mockldap==0.3.0.post1,nose==1.3.7,pip-tools==3.5.0,pluggy==0.13.1,prison==0.1.3,py==1.10.0,pyasn1==0.4.8,pyasn1-modules==0.2.8,pycodestyle==2.4.0,pyflakes==2.0.0,PyJWT==1.7.1,pyrsistent==0.14.11,python-dateutil==2.8.0,python-ldap==3.3.1,python3-openid==3.1.0,pytz==2018.9,PyYAML==5.1,six==1.12.0,SQLAlchemy==1.3.1,SQLAlchemy-Utils==0.33.9,toml==0.10.2,tox==3.5.3,typing-extensions==3.7.4.3,virtualenv==20.2.2,Werkzeug==0.15.5,WTForms==2.2.1,zipp==3.4.0
postgres run-test-pre: PYTHONHASHSEED='2439878456'
postgres runtests: commands[0] | nosetests --stop -v --with-coverage --cover-package=flask_appbuilder flask_appbuilder.tests '--ignore-files=test_mongoengine\.py'
test_ldapsearch (flask_appbuilder.tests._test_ldapsearch.LDAPSearchTestCase) ... /home/pi/PycharmProjects/Flask-AppBuilder/.tox/postgres/lib/python3.7/site-packages/flask_sqlalchemy/__init__.py:814: UserWarning: Neither SQLALCHEMY_DATABASE_URI nor SQLALCHEMY_BINDS is set. Defaulting SQLALCHEMY_DATABASE_URI to "sqlite:///:memory:".
  'Neither SQLALCHEMY_DATABASE_URI nor SQLALCHEMY_BINDS is set. '
/home/pi/PycharmProjects/Flask-AppBuilder/.tox/postgres/lib/python3.7/site-packages/flask_sqlalchemy/__init__.py:835: FSADeprecationWarning: SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and will be disabled by default in the future.  Set it to True or False to suppress this warning.
  'SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and '
ok
test_ldapsearchfilter (flask_appbuilder.tests._test_ldapsearch.LDAPSearchTestCase) ... /home/pi/PycharmProjects/Flask-AppBuilder/.tox/postgres/lib/python3.7/site-packages/flask_sqlalchemy/__init__.py:835: FSADeprecationWarning: SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and will be disabled by default in the future.  Set it to True or False to suppress this warning.
  'SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and '
ok
test_register_and_attach_dynamic_role (flask_appbuilder.tests._test_oauth_registration_role.OAuthRegistrationRoleTestCase) ... ok
test_register_and_attach_static_role (flask_appbuilder.tests._test_oauth_registration_role.OAuthRegistrationRoleTestCase) ... ok
test_self_registration_not_enabled (flask_appbuilder.tests._test_oauth_registration_role.OAuthRegistrationRoleTestCase) ... ok
test_create_admin (flask_appbuilder.tests.test_0_fixture.TestData) ... ERROR

======================================================================
ERROR: test_create_admin (flask_appbuilder.tests.test_0_fixture.TestData)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/pi/PycharmProjects/Flask-AppBuilder/flask_appbuilder/tests/test_0_fixture.py", line 22, in setUp
    self.appbuilder = AppBuilder(self.app, self.db.session)
  File "/home/pi/PycharmProjects/Flask-AppBuilder/flask_appbuilder/base.py", line 148, in __init__
    self.init_app(app, session)
  File "/home/pi/PycharmProjects/Flask-AppBuilder/flask_appbuilder/base.py", line 202, in init_app
    self.sm = self.security_manager_class(self)
  File "/home/pi/PycharmProjects/Flask-AppBuilder/flask_appbuilder/security/sqla/manager.py", line 77, in __init__
    self.create_db()
  File "/home/pi/PycharmProjects/Flask-AppBuilder/flask_appbuilder/security/sqla/manager.py", line 97, in create_db
    exit(1)
  File "/usr/lib/python3.7/_sitebuiltins.py", line 26, in __call__
    raise SystemExit(code)
SystemExit: 1
-------------------- >> begin captured logging << --------------------
flask_appbuilder.security.sqla.manager: ERROR: DB Creation and initialization failed: No module named 'psycopg2'
--------------------- >> end captured logging << ---------------------

```
 
## 0.3.3 No module named 'psycopg2'
```
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ pip install psycopg2
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting psycopg2
  Using cached https://www.piwheels.org/simple/psycopg2/psycopg2-2.8.6-cp37-cp37m-linux_armv7l.whl (459 kB)
Installing collected packages: psycopg2
Successfully installed psycopg2-2.8.6
```
then run the tox command again... but still: `No module named 'psycopg2'` (end of output shown below, before next `pip install` ... )

```
Ran 6 tests in 14.629s

FAILED (errors=1)
ERROR: InvocationError for command '/home/pi/PycharmProjects/Flask-AppBuilder/.tox/postgres/bin/nosetests --stop -v --with-coverage --cover-package=flask_appbuilder flask_appbuilder.tests --ignore-files=test_mongoengine\\.py' (exited with code 1)
__________________________________________________________________________________________________________________ summary ___________________________________________________________________________________________________________________
ERROR:   postgres: commands failed
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ pip install psycopg2-binary
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting psycopg2-binary
  Using cached https://www.piwheels.org/simple/psycopg2-binary/psycopg2_binary-2.8.6-cp37-cp37m-linux_armv7l.whl (459 kB)
Installing collected packages: psycopg2-binary
Successfully installed psycopg2-binary-2.8.6
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ tox -e postgres

```
... various things tried around this. The most annoying thing is that I know I got past this error in the past . . . I don't event use postgres in my projects...

## 0.4 tox -e api-sqlite

maybe can sidestep the issue if use api-sqlite instead -> yes, we now get a few extra pass before the fail:
```
(venv) pi@rpi4b:~/PycharmProjects/Flask-AppBuilder $ tox -e api-sqlite
GLOB sdist-make: /home/pi/PycharmProjects/Flask-AppBuilder/setup.py
api-sqlite create: /home/pi/PycharmProjects/Flask-AppBuilder/.tox/api-sqlite
api-sqlite installdeps: -rrequirements.txt, -rrequirements-dev.txt
api-sqlite inst: /home/pi/PycharmProjects/Flask-AppBuilder/.tox/.tmp/package/1/Flask-AppBuilder-3.1.1.zip
api-sqlite installed: apispec==3.3.0,appdirs==1.4.4,attrs==19.1.0,Babel==2.6.0,black==19.3b0,Click==7.0,colorama==0.4.1,coverage==4.5.3,defusedxml==0.5.0,distlib==0.3.1,dnspython==1.16.0,email-validator==1.0.5,filelock==3.0.12,flake8==3.6.0,flake8-import-order==0.18,Flask==1.1.1,Flask-AppBuilder @ file:///home/pi/PycharmProjects/Flask-AppBuilder/.tox/.tmp/package/1/Flask-AppBuilder-3.1.1.zip,Flask-Babel==1.0.0,Flask-JWT-Extended==3.18.0,Flask-Login==0.4.1,Flask-OpenID==1.2.5,Flask-SQLAlchemy==2.4.0,Flask-WTF==0.14.2,funcparserlib==0.3.6,idna==2.9,importlib-metadata==3.3.0,itsdangerous==1.1.0,Jinja2==2.10.1,jmespath==0.9.5,jsonschema==3.0.1,MarkupSafe==1.1.1,marshmallow==3.5.1,marshmallow-enum==1.5.1,marshmallow-sqlalchemy==0.23.0,mccabe==0.6.1,mockldap==0.3.0.post1,nose==1.3.7,pip-tools==3.5.0,pluggy==0.13.1,prison==0.1.3,py==1.10.0,pyasn1==0.4.8,pyasn1-modules==0.2.8,pycodestyle==2.4.0,pyflakes==2.0.0,PyJWT==1.7.1,pyrsistent==0.14.11,python-dateutil==2.8.0,python-ldap==3.3.1,python3-openid==3.1.0,pytz==2018.9,PyYAML==5.1,six==1.12.0,SQLAlchemy==1.3.1,SQLAlchemy-Utils==0.33.9,toml==0.10.2,tox==3.5.3,typing-extensions==3.7.4.3,virtualenv==20.2.2,Werkzeug==0.15.5,WTForms==2.2.1,zipp==3.4.0
api-sqlite run-test-pre: PYTHONHASHSEED='4114091840'
api-sqlite runtests: commands[0] | nosetests --stop -v --with-coverage --cover-package=flask_appbuilder flask_appbuilder.tests '--ignore-files=test_mongoengine\.py'
test_ldapsearch (flask_appbuilder.tests._test_ldapsearch.LDAPSearchTestCase) ... /home/pi/PycharmProjects/Flask-AppBuilder/.tox/api-sqlite/lib/python3.7/site-packages/flask_sqlalchemy/__init__.py:814: UserWarning: Neither SQLALCHEMY_DATABASE_URI nor SQLALCHEMY_BINDS is set. Defaulting SQLALCHEMY_DATABASE_URI to "sqlite:///:memory:".
  'Neither SQLALCHEMY_DATABASE_URI nor SQLALCHEMY_BINDS is set. '
/home/pi/PycharmProjects/Flask-AppBuilder/.tox/api-sqlite/lib/python3.7/site-packages/flask_sqlalchemy/__init__.py:835: FSADeprecationWarning: SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and will be disabled by default in the future.  Set it to True or False to suppress this warning.
  'SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and '
ok
test_ldapsearchfilter (flask_appbuilder.tests._test_ldapsearch.LDAPSearchTestCase) ... /home/pi/PycharmProjects/Flask-AppBuilder/.tox/api-sqlite/lib/python3.7/site-packages/flask_sqlalchemy/__init__.py:835: FSADeprecationWarning: SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and will be disabled by default in the future.  Set it to True or False to suppress this warning.
  'SQLALCHEMY_TRACK_MODIFICATIONS adds significant overhead and '
ok
test_register_and_attach_dynamic_role (flask_appbuilder.tests._test_oauth_registration_role.OAuthRegistrationRoleTestCase) ... ok
test_register_and_attach_static_role (flask_appbuilder.tests._test_oauth_registration_role.OAuthRegistrationRoleTestCase) ... ok
test_self_registration_not_enabled (flask_appbuilder.tests._test_oauth_registration_role.OAuthRegistrationRoleTestCase) ... ok
test_create_admin (flask_appbuilder.tests.test_0_fixture.TestData) ... ok
test_create_ro_user (flask_appbuilder.tests.test_0_fixture.TestData) ... ok
test_data (flask_appbuilder.tests.test_0_fixture.TestData) ... ok
REST Api: Test auth login CSRF ... FAIL

======================================================================
FAIL: REST Api: Test auth login CSRF
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/pi/PycharmProjects/Flask-AppBuilder/flask_appbuilder/tests/test_api.py", line 89, in test_auth_login
    self.assertEqual(rv.status_code, 200)
AssertionError: 401 != 200

[...]

Ran 9 tests in 40.640s

FAILED (failures=1)
ERROR: InvocationError for command '/home/pi/PycharmProjects/Flask-AppBuilder/.tox/api-sqlite/bin/nosetests --stop -v --with-coverage --cover-package=flask_appbuilder flask_appbuilder.tests --ignore-files=test_mongoengine\\.py' (exited with code 1)
__________________________________________________________________________________________________________________ summary ___________________________________________________________________________________________________________________
ERROR:   api-sqlite: commands failed
```

