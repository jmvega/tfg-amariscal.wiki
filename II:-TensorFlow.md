frozen_inference_graph.pb, is a frozen graph that cannot be trained anymore, it defines the graphdef and is actually a serialized graph
Esta dentro del modulo de detección de objetos ssdlite_mobilenet_v2_coco_2018_05_09

mscoco_label_map.pbtxt contiene los objetos que puede detectar en el siguiente formato:
item {
  name: "/m/015qff"
  id: 10
  display_name: "traffic light"
}

CPU_temp=$(cat /sys/class/thermal/thermal_zone1/temp)
GPU_temp=$(cat /sys/class/thermal/thermal_zone2/temp)

cpu=$((CPU_temp/1000))
gpu=$((GPU_temp/1000))

alias temp="source ~/.bashrc && echo CPU: $cpu GPU: $gpu"