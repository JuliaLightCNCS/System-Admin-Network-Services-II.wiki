This project is to build a Dockerized Wordpress at the end of it. 

**Basic Information**
- IPv4 address: 10.0.3.12
- Hostname: docker01-julia
- Set to LAN not WAN

**Basic Information Picture**

![docker ip](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/8bfc7b96-d821-43ae-bcad-dcad60ec3f30)

**Differences In Set Up**
- Have to edit a whole file with correct indentation
- The adding a user to a group is one or two more commands but it's more simple

**Basic Setup Commands**
- sudo vi /etc/netplan/01-network-manager-all.yaml
- sudo netplan apply
- ip a
- ip route show
- run -h custom.hostname -ti ubuntu bash
- hostnamectl
- sudo adduser julia
- sudo usermod -aG adm julia 
- sudo adduser julia sudo 
- id julia
- su - julia

**Installing Docker**
- sudo apt update
- sudo apt install apt-transport-https ca-certificates curl software-properties-common
- curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
- sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
- sudo apt install docker-ce
- sudo systemctl status docker
- sudo usermod -aG docker julia
- su - julia
- groups

**Docker Arch Linux Container Commands**
- cat /etc/lsb-release
- echo "Current Kernal is: $(uname -a)"
- docker run -it archlinux /bin/uname -a

**Other Commands**
- docker run -d -P training/webapp python app.py
- docker ps

**Deliverables for Lab**

[Lab Deliverables](https://docs.google.com/document/d/1cGiV7_DKADcxajxyDvbiyyNx9GRYDWcBlLuwus7GyTI/edit?usp=sharing)