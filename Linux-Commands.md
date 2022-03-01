Http server setup
-----------------
cvlc --no-audio v4l2:///dev/video0 --v4l2-chroma MJPG --v4l2-height 640 --v4l2-width 480 --sout '#standard {access=http,mux=mpjpeg,dst= :8554/}'

cvlc --no-audio v4l2:///dev/video0 --v4l2-chroma MJPG --v4l2-height 640 --v4l2-width 480 --sout '#transcode {vcodec=mjpg,fps=30}:standard {access=http,mux=mpjpeg,dst= :8554/}'

cvlc -vvv v4l2:///dev/video0  --sout '#rtp{dst=192.168.2.6,port=8000}'
cvlc --no-audio -vvv sample1.mp4 --sout '#rtp{sdp=rtsp://192.168.2.6:8000/}'
cvlc --no-audio -vvv sample1.mp4 --v4l2-chroma MJPG --v4l2-height 640 --v4l2-width 480 --sout '#rtp{sdp=rtsp://192.168.2.6:8000/}'

To check Port is in busy
------------------------
sudo lsof -i:8554

vlc video streaming
-------------------
https://wiki.videolan.org/Documentation:Streaming_HowTo/Advanced_Streaming_Using_the_Command_Line/
https://wiki.videolan.org/Documentation:Streaming_HowTo/Command_Line_Examples/

Run docker images
-----------------
docker run -i -t <image name/id> 
docker run -i -t <image id> --name <container name>

To get into running container bash terminal
-------------------------------------------
docker exec -it <container id/name> bash

To start a exited container
---------------------------
docker start <container id>

To build docker image from "Dockerfile" 
---------------------------------------
docker build . -t <any_name> -f <docker_file_path>

To remove killed containers from cache
--------------------------------------
docker system prune 

Docker additional
-----------------
docker ps -a
docker container ls
docker images
docker -v
docker info
docker stats
top #to view running processes
kill -9 <pid> #to kill process with process id=pid
systemctl start dockerd#start docker
docker cp <file_path>  container_name:<dest_file_path>
docker stop <container_name>
docker start <container_name>
docker rm <container_name>
docker rmi <image_id>
docker inspect <container_name>

Azure edge
----------
sudo systemctl restart iotedge
iotedge list 
iotedge restart <module>
iotedge logs -f <module>
sudo gedit /etc/iotedge/config.yml

Linux Commands
--------------
sudo systemctl stop/start/status mosquitto
ls /dev/video*
lsof <file_path>  #to list out opened files
lsof /dev/video0  #to see cam busy
ps -a 
ps -eaf | grep <process name>

initializing openvino environment
----------------------------------
source /opt/intel/openvino/bin/setupvars.sh

running object detection python script
--------------------------------------
python3 object_detection_demo_ssd_async.py -m frozen_inference_graph.xml -i  cam --labels frozen_inference_graph.labels --numberofcameras  1  --http_ip 192.168.2.112:8554 -l /opt/intel/openvino_2019.3.334/inference_engine/samples/build/intel64/Release/lib/libcpu_extension.so -mqtt_ip 172.17.0.1 -mqtt_port 1883 -render TRUE  -d HDDL

Training object detection model using tensorflow
------------------------------------------------
https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10

Mounting Volume example
---------------------------
volumes ={'/tmp/.X11-unix/' : {'bind' : '/tmp/.X11-unix' , 'mode':'rw'} 

To check NCS Stick connected
----------------------------
lsusb | grep 2485

i2cdetect -l

SCP
----
sudo scp -r  controller@192.168.2.5:/opt/intel/openvino_2020.1.023 /opt/intel/openvino_2020.1.023

Install Python 3.6 into Ubantu 16.04
-------------------------------------
http://ubuntuhandbook.org/index.php/2017/07/install-python-3-6-1-in-ubuntu-16-04-lts/

To set symlink:
sudo rm /usr/bin/python3
sudo ln -s python3.5 /usr/bin/python3

pip error solution:
change the from pip._internal import main into from pip import main 

Change Hostname
--------------
sudo hostnamectl set-hostname localhost
hostname

Port Opening
------------
sudo ufw allow 9001

Configuring Mosquitto
---------------------
sudo vim /etc/mosquitto/conf.d/default.conf
Add follwing lines:
	port 1883
	listener 9001
	protocol websockets

sudo ufw allow 9001
sudo systemctl restart mosquitto
mosquitto -c /etc/mosquitto/conf.d/default.conf #starting mosquitto service with config file
mosquitto_sub -t topic #Subscribing to topic

Changing file/folder permissions
-----------------------
chmod +x <file>
chmod 755 <file>

Changing ownership and group
----------------------------
chown -R <user><group> <folder>

Replacing a string
--------------------
sed -i -e 's/<old string>/<new string>/g' <file path>

Iot Hub Commands
----------------
az extension add --name azure-cli-iot-ext
az iot hub generate-sas-token --duration 3600 -n <IoT Hub name>
az iot hub monitor-events -n <hub name> 
az iot hub monitor-events --hub-name <IoT hub name>

Linux command - Know OS
----------------------
lsb_release -a
uname -a

SSH
----
ssh -i <key path> <username>@<ipaddr>
ssh <user>@<ip addr>

scp -i <key path> <file> <username>@<ipaddr>:<path>

How to transfer file to Linux VM from Windows Device:
-	Set up SSH Public Key Authentication:
o	On your Windows device, generate key pair: ssh-keygen 
o	On your Linux VM, copy the public key generated
	Go the .ssh folder (cd .ssh/)
	Go to the “authorized_keys” file in the .ssh folder and add your public key from the Windows device to it (usually found in the .ssh/id_rsa.pub file) 
•	Note: Do not remove anything from the file,  just add the key in a new line
	The Public Key Authentication step allows the transfer of files between the two machines without asking for a password
o	Copy the file using the following command: 
	scp <file> iotedge-user@<IP address>:<PATH>
	The Linux Virtual machine’s IP address can be found via the Get-EflowVmAddr command (in Powershell)
o	scp Connect_Edge_Devices_to_Azure_IoT.zip iotedge-user@172.19.94.180:/tmp/