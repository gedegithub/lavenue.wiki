Welcome to the lavenue wiki!

from a terminal, exec

[go to path:] /lavenue/manage.py
	    
[activate env] source venv_name/bin/activate

[install project requirments]
python3 -m pip install --user --upgrade pip
pip install -r requirements.txt

[collect static data]
python3 manage.py collectstatic

[create data base]
python3 manage.py migrate

[create django admin]
python3 manage.py createsuperuser

[run server to exec lavenue]
python manage.py runserver
