#Deployment to server

## Create the docker image
```
cd server
activator dist
cd ..
docker build -t gbecan/models2016-program
docker push gbecan/models2016-program
```

## Deploy to server
```
ssh atmosphere@atmosphere
cd models2016
./update.sh
```

The script displays the internal address of the container.
We now have to update the nginx configuration.

```
nano /etc/nginx/sites-enabled/models2016-program
nginx -s reload
```
