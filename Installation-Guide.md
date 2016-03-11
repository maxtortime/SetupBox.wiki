#server-side 설치를 위한 Guide - for Redhat

```sh
$ git clone https://github.com/maxtortime/SetupBox.git
$ ./server_install.sh # (superuser 권한이 필요한 작업이 있습니다. (svn, node.js, pip, virtualenv 설치))
```

현재 폴더에서 아래를 진행합니다.

```sh
#activate venv...
$ source venv/bin/activate

#install requirements
(venv) sudo pip install -r requirements.txt

#make database for user
(venv) python setupbox/web_server/db.py create_db
(venv) python setupbox/web_server/db.py db init
(venv) python setupbox/web_server/db.py db migrate
(venv) python setupbox/web_server/db.py db upgrade

#bower install
(venv) cd setupbox/web_server
(venv) bower install
(venv) cd ../..

#run server
(venv) nohup venv/bin/python setupbox/web_server/runserver.py > /dev/null &
```