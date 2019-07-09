NooBaa requires MongoDB as its metadata DB. NooBaa image no longer runs MongoDB internally, so it is required to connect NooBaa to a MongoDB instance that runs externally to NooBaa container.

The easiest way to do that is by running MongoDB in a container, alongside NooBaa container, and connect the two containers to the same docker network.

1. Create a new docker network:
   ```
   docker network create noobaa-net
   ```
2. run MongoDB 3.6 container
   ```
   docker run -d --name mongo --network noobaa-net -p 27017:27017 mongo:3.6
   ```
3. run NooBaa container from a prebuilt image (in this example an image named `noobaa` is used).  
the url for mongo should be passed as an env variable. the URL is composed of the name given to the mongo container in step 2 and the DB name which is `nbcore`. In this example it is `mongodb://mongo/nbcore`
   ```
   docker run -d --env=MONGODB_URL=mongodb://mongo/nbcore --name noobaa --network noobaa-net -p 80:6001 -p 443:6443 -p 8080:8080 -p 8443:8443 -p 8444:8444 noobaa
   ```
4. That's it. NooBaa management console should be available on `http://127.0.0.1:8080`

logs for each container can be viewed using `docker logs [container name]`