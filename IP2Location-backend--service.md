## Running the service

The service can be run as a standalone binary, or as a Docker container. Having a Redis instance running is a prerequisite for both options. To run a new Redis instance as a Docker container, refer the sample script provided: 
scripts start_redis.sh 
```
./bin/ip2location-pfsense service
```

### Standalone binary

To run the service as a standalone binary, run the following command:
```
./bin/ip2location-pfsense service
```

### Docker (WIP)

For convenience, a WIP Dockerfile is provided. To build the Docker image, run:
```
docker build -t ip2location-pfsense .
```

To run the Docker image, command:
```
docker run -d --name ip2location-pfsense ip2location-pfsense
```