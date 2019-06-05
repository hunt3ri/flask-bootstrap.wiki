## Installing venv locally
If you prefer to have the venv locally you can set PIPENV_VENV_IN_PROJECT
```
set PIPENV_VENV_IN_PROJECT=true
pipenv install --dev
```

## Docker
The docker container can be built and run manually like so:
```
docker build -t flask-bootstrap .
docker run -d -p 8080:8000 flask-bootstrap
```

### Tagging a build
The following can be run to tag a build, where ```simple``` is the given tag
```
docker tag flask_bootstrap flask_bootstrap:simple
```