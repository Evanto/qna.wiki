After installing Docker, try running 
`docker ps`
If you're getting the following error
```
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied

```

add your current user to the 'docker' group:
```
exec su -l $USER
```
To check that your user is now added to the 'docker' group:
```
groups
```
The 'docker' group should be now listed in the output among other groups your current user belongs to. 

Links: 
* [Can't add user to docker group](https://stackoverflow.com/questions/56305613/cant-add-user-to-docker-group)

```
```