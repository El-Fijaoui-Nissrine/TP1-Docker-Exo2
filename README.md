#  TP1 Docker – Exercise 2: Advanced Container Manipulation

##  Objective
This exercise explores **advanced Docker container operations**, including interactive containers, file transfers, and creating custom images.
##  Steps Performed
###   1 :  Run an Ubuntu container in interactive mode
```bash
docker run -it ubuntu
```
![e1](./images/e1.png)
**-it** gives you interactive access to the container’s terminal.
### 2 :Install useful tools
```bash
apt update
apt install -y curl vim
```
- Installs curl (for web requests) and vim (a text editor).
###  3 : Create a text file
```bash
echo "Hello from inside the container!" > test.txt
cat test.txt
```
![e3](./images/e3.png)
###  4 : Detach from the container without stopping it
```bash
Ctrl + P, then Ctrl + Q
```
- This keeps the container running in the background.
### 5 : Copy the file from the container to local machine
- list running containers
```bash
docker ps
```
-  copy the file to  local machine
```bash
docker cp <container_id>:/test.txt .
```
![e5](./images/e5.png)
### 6 :Edit the file on local and copy the modified file back into the container
```bash
docker cp test.txt <container_id>:/test.txt
```
![e6](./images/e6.png)
### 7: Reconnect to the container and verify the changes
```bash
docker exec -it <container_id> bash
cat test.txt
```
![e7](./images/e7.png)
### 8 : Create a new image from the modified container
```bash
docker commit <container_id> ubuntu-custom:1.0
```
![e8](./images/e8.png)
### 9: Run a new container from your custom image
```bash
docker run -it ubuntu-custom:1.0
cat test.txt
```
![e9](./images/e9.png)
### 10 : Monitor container performance
```bash
docker stats
```
