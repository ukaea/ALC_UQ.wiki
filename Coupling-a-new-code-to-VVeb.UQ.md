This page details the procedure for setting up a new code to run under the VVeb.UQ app. This requires that a Docker container of the users code exists as well as the creation of a pair of scripts for handling the passing of input data between the VVeb.UQ app and the users code. The first of these scripts needs to read the uncertain input data from wherever it is stored, along with its uncertainties, and write them to a standard format file supported by the VVeb.UQ app. This script must be run by the user prior to submitting the VVeb.UQ run. At present two formats are supported: a NetCDF format and a simpler csv format. The csv format however only supports Gaussian distributed variables and parameter scans whereas the NetCDF format supports a range of input distributions. The VVeb.UQ app will read this file and use it to create a driver file for either DAKOTA or EasyVVUQ when the job is submitted to the cloud. 

During each iteration the app will then sample new values for the uncertain data according to the provided information about the distributions for these variables and either write a second csv file containing this new data or append this information to the existing NetCDF file. The second script which must be provided reads the updated data values provided by DAKOTA or EasyVVUQ and presents this data to the code in the appropriate way, presumably by updating a namelist or some other input data files that the code expects. This script must be run inside the users code container prior to executing the code itself.

While to a large degree these scripts must be bespoke as they are depdent on the details of where the required input data for the code is stored as well as the file formats the code expects to read, python tools have been provided to ease the process of constructing and reading the NetCDF or csv file that the app expects. These tools expect input data in standard formats ( simple dictionaries of numpy arrays or Xarray datasets ) and use this to construct the desired files. Conversely they allow the files to be read easily, returning these same structures. Hopefully these tools simplify the process of creating the needed scripts. 

Example scripts have been produced demonstrating the use of these tools. They are stored under ALC_UQ/user_interface/example_scripts. The first script 'example_sample.py' demonstrates the various tools for reading and writing files used for an uncertainty quantification (sampling) run of VVeb.UQ. The second script 'example_scan.py' demonstrates these tools in the context of preparing a parameter scan. A description of the most simple use case, a UQ run with python dictionaries, is given below. For details of how to use the provided functions with Xarray datasets and/or perform parameter scans, please refer to the example scripts, it is quite similar.

## Writing and Reading python dictionaries

Firstly, in order to use the tools it is easiest to add the python directory inside the app repostiory to the PYTHONPATH. To do this execute the following:

`export PYTHONPATH=$PYTHONPATH:<path_to_ALC_UQ>/ALC_UQ/user_interface/python/`

With these files on the PYTHONPATH it should be possible to import the DakotaFile class into scripts:

`from dakota_file import DakotaFile`

Creation of the desired file involves creating an instance of the DakotaFile class and calling member functions to pass the required uncertain data before eventually writing the file. The example below demonstrates the case of creating and then reading a netCDF file for a simple UQ run with an array of uncertain data provided using a python dictionary. For other example cases please refer to the example scripts.

### Script 1 : Writing the input NetCDF file 

`from dakota_file import DakotaFile`

First create an instance of the DakotaFile class

`netcdf = DakotaFile()`

Now provide a settings dictionary which configures how the job will run. This should specify how many samples are desired, how the sampling should be performed (pure MC or Latin Hypercube Sampling) as well as a random number seed for the run. The example below sets up a latin hypercube sampling run with 100 samples and a random number seed of 24:

`settings = { 'sample_type':'lhs', 'samples':100, 'seed':24 }`

`netcdf.add_settings(settings)`

Now we add some uncertain data. For Gaussian uncertain data we must provide two arrays, one for the means and one for the standard deviations. It is also necessary to provide a name for the variable in case many sets of Gaussian uncertain data are added.

`name = 'test_normal'`

`var_type = 'normal'`

Now specify the input data and add it to a dictionary:

`means = np.rand( 4,3 )`

`sds   = np.rand( 4,3 )`

`variables = { 'means' : means , 'std_deviations' : sds }`

Calling the 'add_variable_from_dict' function with the above information then creates an entry in the netcdf file for these variables:

`netcdf.add_variable_from_dict( name, var_type, variables )`

Other datasets can be added with different names by repeating this procedure. It's also possible to add data which are drawn from different distributions. The supported distributions are discussed in the DAKOTA reference manual and user guide. Finally, when all uncertain data has been added in this way, call the following function to write the file:

`netcdf.write('DAKOTA.nc')`

## Script 2 : Reading the sampled data from the updated NetCDF file

When the VVeb.UQ app is run, multiple instances of the users container will be spun up on cloud resources. These instances will be provided with updated versions of the above file with new sampled data. The second script must read this updated file and modify the code input files using the sampled data. The following example demonstrates reading the data above back into a dictionary so that it can be passed to the user code:

Again import the DakotaFile class. This means that the python directory from the ALC_UQ repository must be included in the users code container.

`from dakota_file import DakotaFile`

Create an instance of the class and then read the NetCDF file into it:

`netcdf = DakotaFile()`

`netcdf.read('DAKOTA.nc')`

To read the data back into a dictionary, call the get_variable_as_dict member function using the name given to the variable above:

`var_dict = netcdf.get_variable_as_dict('test_normal')`

The returned dictionary will contain both the 'means' and 'std_deviations' entries passed above, but also a new 'values' entry containing the sampled data for this iteration. This data should then be used to update the code input files:

`new_data = var_dict['values']`

For assistance with containerising a code or development of the coupling scripts needed to run the VVeb.UQ app, please contact either S. Pamela or J. Buchanan.


