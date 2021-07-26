Welcome to the lavenue wiki!


[go to path] /lavenue/manage.py
	    
[activate env] source venv_name/bin/activate

[to install project requirements]
python -m pip install --user --upgrade pip
pip install -r requirements.txt

[to collect static file]
python3 manage.py collectstatic

[to create db sqlite]
python3 manage.py migrate
	
[to create admin user account]
python3 manage.py createsuperuser

[to run app server]
python manage.py runserver

Errors in windows 

1) jsonField error:
         1) go to DLLs directory where Python is located
	 2) delete or rename sqlite3.dll
	 3) download new sql extension for jason as per windows version: https://www.sqlite.org/download.html
	 4) extract new sqlite3.dll and paste it in DLLs directory
2) to run app in windows, redis config is necessary. But the app can easily be run in any mac pc.