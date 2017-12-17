### Deployment

Deepyou application is a python based web application. Deepyou application is written in Python 3 and Django framework is used for the development. To run the application, you need python 3 and install the all necessary python libraries that are in requirement.txt file in the project.

 

Fortunately, docker used for this project and you do not need to install python 3 and all libraries that requires to run the application.

To deploy deepyou application, you need a machine that has docker installed.

 

### What is Docker

Docker is a software containerization platform. Once you setup docker to a machine, all you need is to create your Dockerfile to deploy your application. The advantage of docker is once you create docker image from a docker file you can make sure the application is going to work all machine that docker installed. So, docker resolves “it’s working on my machine” dilemma.

 

### Dockerfile

You need a Dockerfile to create a docker image.

There is a Dockerfile already created for deepyou application. So, in order to deploy deepyou application, you need to create a docker image from the Dockerfile.

Dockerfile that created for this project is shown below:

 

FROM python:3.6

 

RUN mkdir Fall2017Swe573

 

COPY ./ /Fall2017Swe573

 

WORKDIR /Fall2017Swe573

 

RUN pip install -r requirements.txt

 

EXPOSE 8000

 

WORKDIR /Fall2017Swe573/swe573

 

RUN python manage.py migrate

 

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]

 

 

 

### Docker Image

 

In order to create a docker image from Dockerfile, you need to run following docker command:

docker build –t deepyou:latest .

 

That command will create a docker image named deepyou:latest. You can give whatever name that you like for the image. In this example, I named the image as deepyou.

 

### Docker Container

Once you create the image you can run it using following command

docker run –d –p 8090:8000 deepyou

 

That command will create a docker container from deepyou image and you should be able to log into the application on localhost:8090

-p parameter helps us to run the application on the port that we would like. In this example, 8090 port number was used but you are free to use any port number that available in your machine.