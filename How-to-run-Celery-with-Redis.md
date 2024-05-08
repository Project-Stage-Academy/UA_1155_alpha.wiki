### To use Redis, download it and install from: https://github.com/tporadowski/redis/releases
Run it with `...Program Files/Redis/redis-cli.exe`
You can check it with command `ping`
***
Instructions on how to use celery and redis:
1. First, you should run our server: `python manage.py runserver`
2. Then, run celery worker, who takes tasks and runs them and save data in Redis: `celery -A forum  worker -l info -P gevent`