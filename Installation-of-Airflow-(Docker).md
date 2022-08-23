Following Wiki page helps the user to installation of Airflow in the Docker environment.

# Major steps to be followed:
---------------------------
1. Create the Docker run time in the machine (i.e. mac)
> *  Docker download for Mac - https://docs.docker.com/desktop/install/mac-install/
> *  Docker download for windows - https://docs.docker.com/desktop/install/windows-install/
2. Identify the airflow official image in the Docker hub.
> *  https://hub.docker.com/r/apache/airflow
3. Download the airflow image to local.
> *  docker pull apache/airflow
4. Run the container from the image.
> *  docker run -p 8080:8080 apache/airflow standalone


