# Nvidia Jetson Nano
![](https://m.media-amazon.com/images/I/51jt-o2nDAL._AC_SL1000_.jpg)

Descargamos la imagen de Ubuntu 18 para Jetson Nano:

https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write

La cargamos es la tarjeta SD con el programa BalenaEtcher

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

Fuente: https://forums.developer.nvidia.com/t/how-to-setup-tigervnc-on-jetson-nano/174244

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

### Instalación de Nvidia TensorRT

<pre>
os="ubuntuxx04"
tag="cudax.x-trt8.x.x.x-yyyymmdd"
sudo dpkg -i nv-tensorrt-repo-${os}-${tag}_1-1_amd64.deb
sudo apt-key add /var/nv-tensorrt-repo-${os}-${tag}/7fa2af80.pub
sudo apt-get update
sudo apt-get install tensorrt
sudo apt-get install python3-libnvinfer-dev
sudo apt-get install uff-converter-tf
sudo apt-get install onnx-graphsurgeon
</pre>

Verificamos que se instaló correctamente:

<pre>
dpkg -l | grep TensorRT
</pre>

### Instalación de torch2rt
Se trata de un conversor de PyTorch a TensorRT

<pre>
git clone https://github.com/NVIDIA-AI-IOT/torch2trt
cd torch2trt
sudo python setup.py install --plugins
</pre>


### Probar estimación de posición humana mediante NVIDIA TensorRT:

https://github.com/NVIDIA-AI-IOT/trt_pose




### Configuración de la camara CSI
<pre>
git clone https://github.com/NVIDIA-AI-IOT/jetcam
cd jetcam
sudo python3 setup.py install
</pre>

### Probar cámara

<pre>
rom jetcam.csi_camera import CSICamera

camera = CSICamera(width=224, height=224, capture_width=1080, capture_height=720, capture_fps=30)
</pre>


### Probar un modelo preentrenado de un coche autónomo capaz de seguir una carretera

Se trata de un notebook en Python

https://github.com/NVIDIA-AI-IOT/jetracer
