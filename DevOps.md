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
App will be running at [http://localhost:8080/](http://localhost:8080/)

### Tagging a build
The following can be run to tag a build, where ```simple``` is the given tag
```
docker tag flask-bootstrap flask-bootstrap:simple
```

### Tagging a build for AWS ECR
You must tag the build using the ECR repo URI, you can apply an additional version if needed, eg
```
docker tag flask-bootstrap 222866594907.dkr.ecr.us-east-1.amazonaws.com/flask-bootstrap:simple
```

### Pushing a build to AWS ECR
You the full AWS URI tag you created above
```
docker push 222866594907.dkr.ecr.us-east-1.amazonaws.com/flask-bootstrap:simple
```