
* IntelliJ which can also be called an intelligent version of the eclipse can be availed for free in https://www.jetbrains.com/idea/download/#section=windows under university account login.

* To make the Docker up and running Hyper-V should be enabled in windows.

* Steps:
1. Open IntelliJ and start Docker.
2. The working java executable file for the container is built by: mvn clean package -U -DskipTests
3. Creating the individual images for worker and frontier:  
   * docker build -t squirrel.worker -f Dockerfile.worker .
   * docker build -t squirrel.frontier -f Dockerfile.frontier .
4. Finally to compose docker image: docker-compose -f docker-compose.yml up 
