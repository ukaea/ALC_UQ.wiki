## Running a web front-end for Dakota

This App enables to run a Docker Apache2-PHP server that can deploy other Docker containers.<br/>
We embed Dakota as a container, which then deploys other containers for each job (instead of just parallelising with MPI).<br/>

The `Dockerfile` of the main app was built by combining two other different cases, namely Apache2-PHP and Docker-in-Docker. The original Dockerfiles can be found in
* Apache2-PHP from: [https://github.com/jpetazzo/dind.git](https://github.com/jpetazzo/dind.git)
* Docker-in-Docker (DinD) from: [https://github.com/alfg/docker-php-apache.git](https://github.com/alfg/docker-php-apache.git)

### Intall Docker
Installation on Ubuntu-19.04 is a bit shifty because Docker is only up to 18.04 at the moment, but it is definitely possible, using:

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable edge test"
sudo apt-get update
apt-cache policy docker-ce
sudo apt-get install -y docker-ce
```

### Build ALC-UQ git repo
Get the code:
```
git clone https://github.com/ukaea/ALC_UQ.git
cd ALC_UQ/VVeb.UQ/
```

Then, build and store the container image for your code. Or, do it with the provided example:
```
cd www/interfaces/example_user_workflow/
docker build -t username/vvuq_example:latest .
docker login -u username
docker push username/vvuq_example:latest
cd -
```
This is the image name that you will need to provide once inside the app.

Then, build the Dakota container image:
```
cd dakota_container/
docker build -t dakota_image .
cd -
```
Note: the Dakota image needs to be called 'dakota_image'.

Then, build and run the app containers as:
```
echo `pwd`/VVebUQ_runs/ > config.in
docker build -t vvebuq .
docker container run --privileged --name dakota_web_front -v /var/run/docker.sock:/var/run/docker.sock -v /root/ALC_UQ/VVeb.UQ/VVebUQ_runs/:/VVebUQ_runs/ -v /root/ALC_UQ/user_interface/:/dakota_user_interface/ -p 8080:80 -d vvebuq
```

Note: you can change the image name 'vvebuq' of the main app to whatever you wish, but the config.in file needs to include the working directory of the app "whatever_path/ALC_UQ/VVeb.UQ/VVebUQ_runs/", hence the prerequisite command. This means you need to make sure the paths in the last command are correct:
```
/root/ALC_UQ/VVeb.UQ/VVebUQ_runs/
/root/ALC_UQ/user_interface/
```
This enables the access of these local directory where things get shared with various containers later on. Then, you can access the web-page by going to:

```
<IP-address>:8080/
```

Of course, in that case it means you need to make sure the port-8080 is allowed on your machine. At STFC Stack this can be done in the security rules.