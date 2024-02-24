**Docker Project**

_The purpose of this is to learn how to use docker. I am building up a docker project with Django and MySQL that will hopefully be functional._

**Things to do Before Starting**
- Install python on docker (sudo apt install python3 -y)
- Install docker-compose on docker (https://docs.google.com/document/d/1faMRED5CNnE5BCRU62W_D1FGNvV5CAhWtNpb2PupGac/edit?usp=sharing)

**Documentation**
- Create a directory: mkdir ./Django-MySQL/
- Enter the directory: cd Django-MySQL
- Make a new file in the directory called dockerfile: vi dockerfile _configure with these settings(make sure to put FROM python:3 a line before the ENV):_

![dockerfile settings](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/85a86a28-6bab-4652-abc6-2e36f8ea128f)

- Make a new file in the directory called requirements: vi requirements.txt _configure with these settings:_

![requirements text](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/c306af0b-2e8c-4264-9e92-d2c91e3f1b6a)

- Make a new file in the directory called docker-compose.yml: vi docker-compose.yml _configure with these settings:_

![yaml](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/aa1f275a-96b2-4246-b8c4-9e5c9e627aec)

- Make sure everything is **saved** and use the command systemctl reboot to refresh the system

- Go back to your django file by: cd django-mysql

- Turn docker-compose on by: docker-compose up

- Verify it's on: docker ps

- To turn off: docker-compose stop

- To run the manage.py file on the django container: docker-compose run --rm web python manage.py migrate

**Video**

https://youtu.be/2H621-8K5bs

**References**
- https://docs.google.com/document/d/1Sfmmw76C1V2ZTxeWdctdDXkvHglF13s7sFHW5nL7A6g/edit?usp=sharing 