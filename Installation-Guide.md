#server-side 설치를 위한 Guide

```sh
$ git clone https://github.com/maxtortime/SetupBox.git
$ ./server_install.sh # (superuser 권한이 필요한 작업이 있습니다. (pip와 virtualenv 설치))
```

현재 폴더에서 아래를 진행합니다.

```sh
echo "activate venv..."
source venv/bin/activate

#install requierments
echo "install requirements..."
sudo pip install -q -r requirements.txt

#make database for user
python setupbox/web_server/db.py db create_db
python setupbox/web_server/db.py db init
python setupbox/web_server/db.py db migrate
python setupbox/web_server/db.py db upgrade

#bower install
cd setupbox/web_server
bower --silent install
cd $pwd

#run server
nohup venv/bin/python setupbox/web_server/__init__.py > /dev/null &
```
