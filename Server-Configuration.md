# Back End server for cov-x.

## Technologies:
- Flask 1.1
- Python 3.6
- Docker

## Goal:
The Back End server should preprocess the image, normalize each byte value, resize the image, classify the blurriness and send the preprocessed file as json request to the model server.

As of 11 Apr 2020 the only format supported is PNG. We are working on a new implementation for DICOM format. Which would allow for a better prediction and faster adoption as it is the universal format for x-ray images. 

## Configuration:

* a .env file inside de `app` folder is needed with the `HOST_ADDRESS` and `HOST_PORT` variables pointing to the model's server.
* After the env file is in place. Run the `run_server.sh` file, which will create a new virtual env, install all requirements and run the `app.py` file.

 
