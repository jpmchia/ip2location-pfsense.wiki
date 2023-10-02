## Getting started

This project requires Go to be installed. Follow the instrucions to download and install Go from: https://go.dev/doc/install. At the time of writing, the latest version is 1.21.1.

The backend service can be run on any platform and OS that supports Go, such as Linux, Windows, MacOS and FreeBSD. For all available ports, refer to: https://go.dev/dl/

## Additional requirements

The service also requires either Redis Stack or Redis server with Redis JSON module installed. Refer to https://redis.io/download/ for available options. It may be hosted on the same host as the backend-service, an existing instance, or a new instance on a different host. 

Please note that TLS / SSL support is not yet completed, so requests / repsonses between the service, pfSense and Redis are not encrypted and therefore it is recommended that either all three are deployed to the same host, or they are deployed on hosts within a private network. 

# pfSense dashboard widget

For the moment, the dashboard widget and supporting files must be manually installed on your pfSense instance. pfSense package to be submitted. Until then, installation requires copying the contents of the pfSense/www folder. 
If you have SSH access configured on the pfSense box, installation is as easy as running the following command from a bash terminal. Installation of the widget should not modify or overwrite any existing, standard pfSense files.

The dashboard widget targets and has been tested on pfSense+ version 23.0.5.1. It may work on other versions, but this has not been tested. The widget is comprised of PHP AJAX and supporting JavaScript packages.

```
./scripts/update_pfsense.sh <username>@<host>
```

Once the files have been copied, the widget can be added to the dashboard by navigating to the pfSense dashboard, expanding the "Available Widgets" panel and then selecting the 'IP2Location' widget. If the "Available Widgets" panel is not visible, navigate to System -> General Setup -> webConfigurator -> Associated Panels Show/Hide and ensure that the checkbox for "Available Widgets" is checked. 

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
