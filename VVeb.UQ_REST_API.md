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

### Upload a zipped data input file (optional)
Note this needs to be a ZIP (.zip) file. It can contain files and folders. It will bee unzipped at the top directory for each run.
```
curl -F 'dataFileToUpload[]=@/path/to/your/data_input.zip' http://<IP-address>:8080/php/upload_data_file.php
```

### Launch the run
To launch a run, use this command:
```
curl -X POST -d 'docker_image_run=spamela2/vvuq_example:latest&n_cpu=3&input_file_name=input_mc.csv&input_file_type=csv&input_data_file_name=data_input.zip' http://<IP-address>:8080/php/create_runs.php
```
where you will need to replace the corresponding entries for the parameters:<br/>
`docker_image_run`: name of the user-code docker image<br/>
`n_cpu`: number of cores available on your machine (to launch many containers at once)<br/>
`input_file_name`: name of the input file containing the values and errors to be sampled<br/>
`input_file_type`: can be either `csv` or `nc` (for netcdf).<br/>
`input_data_file_name`: name of the zipped data input file containing additional inputs for your run (needs to be "none" if not used!).<br/>

### List previous runs
This command will give you a list of all the previous runs you've launched. These are typically tagged with the date/time of the launch, as well as the user-code docker image name:
```
curl -X GET http://<IP-address>:8080/php/list_runs.php
```

### List data contained inside a run
This will show you how many containers have been launched inside a run, and what files+folders the run-dir of a container includes (assuming all containers include the same files+folders).
```
curl -X POST -d 'run_name=run_name' http://<IP-address>:8080/php/list_run_files.php
```

### Download run data
To download the entire data produced by a run, into a file named `run_data.zip`, use the command:
```
curl -X POST -d 'run_name=run_name' --output run_data.zip http://<IP-address>:8080/php/download_run.php
```

### Download selected files from run
If you do not want to download the entire run, you can download only specific files and/or folders, using the command:
```
curl -X POST -d 'run_name=run_name&files[]=filename1.txt&files[]=filename2&files[]=foldername' --output run_data.zip http://<IP-address>:8080/php/download_run_files.php
```

### Remove containers belonging to a run
This will stop and delete all docker containers belonging to a specified run named `run_name`:
```
curl -X POST -d 'run_name=run_name' http://<IP-address>:8080/php/delete_run.php
```

### Remove data belonging to a run
Similarly, to remove all the data corresponding to a run, simply:
```
curl -X POST -d 'run_name=run_name' http://<IP-address>:8080/php/delete_run_data.php
```

## New instructions (under development)
First set the IP-address of the App as environment variable, eg.
```
export VVEBUQ_IP_ADDRESS=192.168.251.205
```

You can also set the PORT number, if not, 8080 will be used as default, eg.
```
export VVEBUQ_PORT=8080
```

Download the code <code>VVebUQ_restAPI.py</code> and use it directly as an executable:
```
chmod +x ./VVebUQ_restAPI.py
./VVebUQ_restAPI.py -f /path/to/your/api/instructions.json
./VVebUQ_restAPI.py -s '{"action":"list-previous-runs"}'
```
where <code>instructions.json</code> contains the restAPI instructions, as described below.<br/>
Instead of providing an <code>instructions.json</code> file, you can provide the JSON data directly as a string, as shown above, using <code>-s</code> instead of <code>-f</code>.

### Upload an input file
Note: file formats allowed are CSV (.csv) and NETCDF (.nc)
```
{
  "action": "upload-input-file",
  "filename": "path/to/your/input/file.csv"
}
```

### Upload a zipped data input file (optional)
Note: file formats allowed are ZIP (.zip) file. It can contain files and folders. It will bee unzipped at the top directory for each run.
```
{
  "action": "upload-data-file",
  "filename": "path/to/your/data/file.zip"
}
```

### Launch a run
```
curl -X POST -d 'docker_image_run=spamela2/vvuq_example:latest&n_cpu=3&input_file_name=input_mc.csv&input_file_type=csv&input_data_file_name=data_input.zip' http://<IP-address>:8080/php/create_runs.php
```
where you will need to replace the corresponding entries for the parameters:<br/>
`docker_image_run`: name of the user-code docker image<br/>
`n_cpu`: number of cores available on your machine (to launch many containers at once)<br/>
`input_file_name`: name of the input file containing the values and errors to be sampled<br/>
`input_file_type`: can be either `csv` or `nc` (for netcdf).<br/>
`input_data_file_name`: name of the zipped data input file containing additional inputs for your run (needs to be "none" if not used!).<br/>




