**Docker Project**

_The purpose of this is to learn how to use docker. I am building up a docker project with Django and MySQL that will hopefully be functional._

**Things to do Before Starting**
- Install python on docker (apt-get install python3.6)
- Install docker-compose on docker( curl -SL https://github.com/docker/compose/releases/download/v2.24.5/docker-compose-linux-x86_64 -o /usr/local/bin/docker-compose )

**Documentation**
- Create a directory: mkdir ./Django-MySQL/
- Enter the directory: cd Django-MySQL
- Make a new file in the directory called dockerfile: vi dockerfile _configure with these settings:_

![dockerfile settings](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/85a86a28-6bab-4652-abc6-2e36f8ea128f)

- Make a new file in the directory called requirements: vi requirements.txt _configure with these settings:_

![requirements text](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/c306af0b-2e8c-4264-9e92-d2c91e3f1b6a)

- Make a new file in the directory called docker-compose.yml: vi docker.compose-yml _configure with these settings:_

![yaml](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/ef329813-5747-4626-b0b2-56629819c489)

**Video**

**References**
- [Docker Project Django and PostgreSQL · Zacham17/my-tech-journal Wiki (github.com)](https://github.com/Zacham17/my-tech-journal/wiki/Docker-Project---Django-and-PostgreSQL)
- [Django samples | Docker Docs](https://docs.docker.com/samples/django/)
- [awesome-compose/django/.docker/docker-compose.yaml at master · docker/awesome-compose (github.com)](https://github.com/docker/awesome-compose/blob/master/django/.docker/docker-compose.yaml)
- [postgres/docker-ensure-initdb.sh at master · docker-library/postgres (github.com)](https://github.com/docker-library/postgres/blob/master/docker-ensure-initdb.sh)
- [Issues · docker-library/mysql (github.com)](https://github.com/docker-library/mysql/issues?q=)
- [Dockerizing a Django + MySQL project - DEV Community](https://dev.to/foadlind/dockerizing-a-django-mysql-project-g4m)