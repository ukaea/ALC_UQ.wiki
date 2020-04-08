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