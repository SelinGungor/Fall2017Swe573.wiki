### Docker conf

`FROM python:3.6`  
`RUN git clone https://github.com/SelinGungor/Fall2017Swe573.git`  
`EXPOSE 8080`  
`WORKDIR /Fall2017Swe573`  
`RUN cd /tree/master/myapp/swe573`  
`CMD ["python", "manage.py", "runserver"]`  


Execute in the same directory  
`docker build -t selin .`

If you see the image run it  
`docker run -d -p 8080:8080 selin`