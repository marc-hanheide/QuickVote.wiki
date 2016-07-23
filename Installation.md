## Install on a Windows Computer
(Windows 10 was used in this example)

### Install Python 2.7
To install Python 2.7 follow the link [here](https://www.python.org/downloads/release/python-2711/) and select "Windows x86 MSI Installer" if you run a 32-bit version of windows or "Windows X86-64 MSI Installer" if you run a 64-bit version of windows.

Follow the standard installation offer using the installer.

### Install web.py
Open a CMD window and navigate the console to `C:\Python27\Scripts`. Once in this location type the following command into your console: `pip install web.py`. You should now have web.py installed.

### Install pymongo
Remaining in the same directory as you were in for installing web.py, enter the command `pip install pymongo`. This module is required to connect to MongoDB.

### Installing MongoDB
To install MongoDB follow the installation instructions available [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/). Once installed either navigate to the bin directory within your MongoDB directory (mine is `C:\Program Files\MongoDB\Server\3.2\bin`) or added the same directory to your system path. If you want to set up MongoDB as a service refer back to the MongoDB instructions. If you wish to use MongoDB as an open console enter `mongod --dbpath "C:\database"` (replace database with desired directory for your database files) into your console.

You should now have an operational instance of MongoDB in place.

### Launching the Application
To launch the application double click **app.py** in the Quick Vote folder or run it from the command line. Open your browser of choice and enter `http://localhost:8212/` to open the application on its default port. If you wish to use a different port edit the **config.py** file and replace **8212** with the new port number, as shown below:

Original:
```python
listen_port = 8212
mongo_host = 'localhost'
mongo_port = 27017
base_url = "http://localhost/"
 # dummy data to stop proxy buffering
dummy_data = range(0, 2048)
```
Modified:
```python
listen_port = 8080
mongo_host = 'localhost'
mongo_port = 27017
base_url = "http://localhost/"
 # dummy data to stop proxy buffering
dummy_data = range(0, 2048)
```

