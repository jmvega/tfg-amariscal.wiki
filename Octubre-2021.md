# Nvidia Jetson Nano
![](https://m.media-amazon.com/images/I/51jt-o2nDAL._AC_SL1000_.jpg)

Descargamos la [imagen](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write) de Ubuntu 18 para Jetson Nano.

La cargamos es la tarjeta SD con el programa BalenaEtcher.

Tras iniciar e instalar Ubuntu, habilitamos SSH para poder conectarse remotamente a la placa.

### Configuramos VNC para poder acceder a la placa con sesión gráfica

<pre>
sudo apt install tigervnc-standalone-server

vncpasswd

cd ~/.vnc 

sudo vim xstartup
</pre>

<pre>
!/bin/sh
export XDG_RUNTIME_DIR=/run/user/1000
export XKL_XMODMAP_DISABLE=1
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb /home/alvaro/.Xresources
xsetroot -solid grey
gnome-session &
</pre>

<pre>
sudo chmod 755 ~/.vnc/xstartup

ls -al /home/alvaro/.Xresources

touch /home/alvaro/.Xresources

cd /etc/systemd/system
</pre>

<pre>
sudo vim vncserver@.service
</pre>

<pre>
[Unit]
Description=Start TigerVNC Server at startup
After=syslog.target network.target

[Service]
Type=forking
User=alvaro
Group=alvaro
WorkingDirectory=/home/alvaro
PIDFile=/home/alvaro/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
ExecStart=/usr/bin/vncserver :%i -depth 24 -geometry 1920x1080 -nolisten tcp
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
</pre>

<pre>
sudo vim /etc/vnc.conf
</pre>

<pre>
localhost = "no";
</pre>

<pre>
sudo vim /etc/gdm3/custom.conf
</pre>

<pre>
AutomaticLoginEnable=true
AutomaticLogin=alvaro
</pre>

<pre>
sudo systemctl daemon-reload 
sudo systemctl enable vncserver@1
sudo systemctl start vncserver@1 
</pre>

Utilizando Remmina nos conectamos a 192.168.1.XXX:5901
[Fuente](https://forums.developer.nvidia.com/t/how-to-setup-tigervnc-on-jetson-nano/174244)

### Instalación de PyTorch

<pre>
wget https://nvidia.box.com/shared/static/p57jwntv436lfrd78inwl7iml6p13fzh.whl -O  torch-1.10.0-cp36-cp36m-linux_aarch64.whl
sudo apt-get install python3-pip libopenblas-base libopenmpi-dev 
pip3 install Cython
pip3 install numpy  torch-1.10.0-cp36-cp36m-linux_aarch64.whl
</pre>


### Instalación de TorchVision
<pre>
sudo apt-get install libjpeg-dev zlib1g-dev libpython3-dev libavcodec-dev libavformat-dev libswscale-dev
git clone --branch <version> https://github.com/pytorch/vision torchvision
cd torchvision
export BUILD_VERSION=0.x.0  # where 0.x.0 is the torchvision version  
python3 setup.py install --user
pip3 install 'pillow<7'
</pre>

### Verificación instalación de PyTorch y TorchVision
![](https://raw.githubusercontent.com/jmvega/tfg-amariscal/main/resources/TorchInstallation.png)

### Verificación instalación de Nvidia TensorRT
![](https://raw.githubusercontent.com/jmvega/tfg-amariscal/main/resources/ValidateTensorRT.png)

### Instalación de torch2rt
Se trata de un conversor de PyTorch a TensorRT

<pre>
git clone https://github.com/NVIDIA-AI-IOT/torch2trt
cd torch2trt
sudo python setup.py install --plugins
</pre>

### Configuración y prueba de la cámara CSI IMX219-77
![](https://m.media-amazon.com/images/I/71u6OTpWatL._AC_SX450_.jpg)

Según especificaciones de la siguiente [página](https://www.seeedstudio.com/IMX219-77-Camera-77-FOV-Applicable-for-Jetson-Nano-p-4608.html), la cámara alcanza 30 fps para resolución QSXGA (2560x2048).

Según especificaciones de la siguiente [página](https://botland.store/nvidia/16894-arducam-imx219-8mpx-14camera-for-nvidia-jetson-nano-m12-noir-arducam-b0187-5904422345112.html), la cámara alcanza 30 fps para 8 Mpx, 60 fps para 1920x1080 y 180 fps para 1280x720.

Con el siguiente comando, que viene ya preinstalado, vemos la cámara en resolución 1920x1080:
<pre>
nvgstcapture-1.0 --image-res=4
</pre>

Y obtenemos la siguiente imagen:

![](https://raw.githubusercontent.com/jmvega/tfg-amariscal/main/resources/imageCSICamera.jpg)

Observamos que el video es muy fluido, en el fichero [outNvgstacpture.txt](https://github.com/jmvega/tfg-amariscal/blob/main/outNvgstacpture.txt) hemos almacenado la salida de dicho comando:
<pre>
bitrate = 4000000
Encoder Profile = High
Encoder control-rate = 1
Encoder EnableTwopassCBR = 0
Output Stream W = 1280 H = 720
Frame Rate = 120.000005 
</pre>

Vemos que aparentemente el frame rate es 120 fps.

A continuación queremos tener acceso a la cámara desde Python y no desde un comando de terminal

Clonamos el siguiente [repositorio](https://github.com/JetsonHacksNano/CSI-Camera) y ejecutamos el fichero [simple_camera.py](https://github.com/JetsonHacksNano/CSI-Camera/blob/master/simple_camera.py)

[simpleCameraOpenCV.py](https://github.com/jmvega/tfg-amariscal/blob/main/simpleCameraOpenCV.py)

En este programa se está utilizando OpenCV para capturar la imagen de la cámara. Observamos que el vídeo igual de fluido que con el comando, pero con un cierto delay. La salida del comando indica lo [siguiente](https://github.com/jmvega/tfg-amariscal/blob/main/outCameraOpenCV.txt):
<pre>
Output Stream W = 1280 H = 720 
Frame Rate = 120.000005 
</pre>

Como vemos, no aparecen las líneas de encoder y bitrate.


Seguimos investigando para capturar la imagen desde Python sin ese delay.

En el siguiente [repositorio](https://github.com/dusty-nv/jetson-inference) se encuentran diversos ejemplos de Deep Learning para la Nvidia Jetson Nano, recorremos el repo y vemos en la ruta python/examples el fichero [imagenet.py](https://github.com/dusty-nv/jetson-inference/blob/master/python/examples/imagenet.py). Se trata de un programa para reconocer animales y clasificarlos con un porcentaje de acierto, para ello captura la imagen de una cámara CSI.
Modificamos dicho archivo para eliminar la detección, solo queremos capturar la imagen.

Dicho fichero es el siguiente [simpleCameraNvidia.py](https://github.com/jmvega/tfg-amariscal/blob/main/simpleCameraNvidia.py)

Para poder ejecutarlo necesitamos compilar el proyecto jetson-inference:

<pre>
sudo apt-get update
sudo apt-get install git cmake libpython3-dev python3-numpy
git clone --recursive https://github.com/dusty-nv/jetson-inference
cd jetson-inference
mkdir build
cd build
cmake ../
make -j$(nproc)
sudo make install
sudo ldconfig
</pre>

Lo ejecutamos y observamos que ese delay no existe, esto puede deberse a que en vez de usar OpenCV aprovecha los NVIDIA TensorRT que dispone la placa.

¿Qué resolución deberíamos usar, 1920x1080 o 1280x720 o 640x480? ¿Y qué frame rate?

### Probar un modelo preentrenado de un coche autónomo capaz de seguir una carretera

Se trata de un notebook en Python

https://github.com/NVIDIA-AI-IOT/jetracer

### TODO

### Probar estimación de posición humana mediante NVIDIA TensorRT:

https://github.com/NVIDIA-AI-IOT/trt_pose

### TODO
