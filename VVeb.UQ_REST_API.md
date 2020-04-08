## Installing required Docker images

If you haven't done so already, you need to build or pull the images for Dakota and the user code.<br/>
User code:
```
cd www/example_user_workflow/
docker build -t username/vvuq_example:latest .
cd -
```
And Dakota:
```
cd dakota_container/
docker build -t dakota_image .
cd -
```

Then, you need to launch the Dakota container with the correct set up of work-directories:
```
docker container run --privileged --name dakota_container -v /var/run/docker.sock:/var/run/docker.sock -v /root/ALC_UQ/VVeb.UQ/VVebUQ_runs/:/VVebUQ_runs/ -v /root/ALC_UQ/user_interface/:/dakota_user_interface/ -id dakota_image;
```

## Run the app
Now you should have everything required to use the REST-API.<br/>
Here is the list of functions provided.<br/>

### Upload an input file
```
curl -F 'fileToUpload[]=@/root/ALC_UQ/VVeb.UQ/www/example_user_workflow/input_mc.csv' http://<IP-address>:8080/php/upload.php
```

### Launch the run
To launch a run, use this command:
```
curl -X POST -d 'docker_image_run=spamela2/vvuq_example:latest&n_cpu=3&input_file_name=input_mc.csv&input_file_type=csv' http://<IP-address>:8080/php/create_runs.php
```
where you will need to replace the corresponding entries for the parameters:<br/>
`docker_image_run`: name of the user-code docker image<br/>
`n_cpu`: number of cores available on your machine (to launch many containers at once)<br/>
`input_file_name`: name of the input file containing the values and errors to be sampled<br/>
`input_file_type`: can be either `csv` or `nc` (for netcdf).<br/>

### List previous runs
This command will give you a list of all the previous runs you've launched. These are typically tagged with the date/time of the launch, as well as the user-code docker image name:
```
curl -X GET http://<IP-address>:8080/php/list_runs.php
```

### Remove containers belonging to a run
To do this, look at the folders inside the running directory:
```
ls VVebUQ_runs/
```
This will contain folders for each run you have launched, for example, a folder named<br/>
`workdir_8-April-2020---12-33-54_spamela2_vvuq_example_latest`.<br/>
Copy that name while replacing the initial `workdir` with `VVebUQ_CONTAINER`.<br/>
To remove the containers belonging to this run, simply execute:
```
for i in `docker ps -aqf name=VVebUQ_CONTAINER_8-April-2020---12-33-54_spamela2_vvuq_example_latest --format="{{.ID}}"` ; do docker rm -f $i ; done
```

### Remove data belonging to a run
To remove the data corresponding to a run, simply remove that directory:
```
rm -rf VVebUQ_runs/workdir_8-April-2020---12-33-54_spamela2_vvuq_example_latest
```
