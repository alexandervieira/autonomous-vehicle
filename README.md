<p align="center">
  <img src="images/infnet.png" width="150" >
</p>

<h3 align="center">INSTITUTO INFNET</h3>

<p align="center">
  <strong>GRADUAÇÃO ENGENHARIA DE COMPUTAÇÃO</strong>
  <br>
  <strong>SISTEMAS ROBÓTICOS</strong>
  <br>
  <strong>2021</strong>
</p>

<p align="right">
  <strong>ALEXANDER VIEIRA DA SILVA</strong>
</p>

## Índice

- [Índice](#índice)
- [Começo rápido](#começo-rápido)
- [Cenário atual](#cenário-atual)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Começo rápido (desenvolvimento)](#começo-rápido-desenvolvimento)
  - [Pré-requisitos](#pré-requisitos)
  - [Compilação ROS (Catkin)](#compilação-ros-catkin)
  - [Execução](#execução)
  - [Firmware ESP32](#firmware-esp32)
- [Erros e solicitações de recursos](#erros-e-solicitações-de-recursos)
- [Contribuição](#contribuição)
- [Criador](#criador)
- [Agradecimentos](#agradecimentos)
- [Direitos e licença](#direitos-e-licença)

## Começo rápido

**Projeto acadêmico**

Autonomous Vehicle — Robô móvel autônomo (modelo Ackermann) com ROS (Robot Operating System) no computador remoto e rosserial_arduino no ESP32. Trabalho acadêmico de conclusão de curso na área de Sistemas Robóticos.

**Stack utilizada**

- ROS Noetic (Robot Operating System)
- Catkin Workspace
- C++ (roscpp) e Python (rospy)
- ESP32 com rosserial_arduino (comunicação via socket TCP)
- Arduino (firmware autovehicle.ino)
- SLAM: Gmapping
- Navegação: move_base com planejadores locais TEB e DWA
- Localização: AMCL
- Sensores: Ultrassom (HC-SR04), VL53L0X (LIDAR/IR), encoders odométricos
- Modelagem: URDF/XACRO, RViz
- Mapas: PGM/YAML
- Dual-core ESP32 com FreeRTOS (3 tarefas: servo, publisher, sensores)

## Cenário atual

Projeto acadêmico de robô móvel autônomo com direção Ackermann. O ESP32 executa o firmware de controle (motores, servos de direção e LIDAR, sensores ultrassônico e infravermelho, encoders) e se comunica com o computador remoto via rosserial_arduino (socket TCP). No lado ROS, o computador executa SLAM com Gmapping, navegação autônoma com move_base, localização com AMCL e visualização via RViz. O robô publica odometria, scans de laser e leituras de sensores, e recebe comandos de velocidade (/cmd_vel) para navegação.

## Estrutura do repositório

Veja como navegar entre pastas aqui:

```text
autonomous-vehicle/
   ├── src/
   │    ├── autovehicle/                 (pacote principal ROS: launch, cfg, frames)
   │    │    ├── launch/
   │    │    │    ├── autovehicle_bringup.launch
   │    │    │    ├── autovehicle_slam.launch
   │    │    │    ├── autovehicle_navigation.launch
   │    │    │    └── autovehicle_rgbd_slam.launch
   │    │    ├── cfg/                    (parâmetros de navegação, RViz)
   │    │    └── package.xml
   │    ├── autovehicle_control/         (firmware ESP32 Arduino)
   │    │    ├── src/firmware/autovehicle.ino
   │    │    └── package.xml
   │    ├── autovehicle_slam/            (SLAM Gmapping, mapas, RViz)
   │    │    ├── launch/
   │    │    ├── maps/
   │    │    ├── rviz/
   │    │    ├── config/
   │    │    └── package.xml
   │    ├── autovehicle_navigation/      (Navegação AMCL/move_base, mapas, RViz)
   │    │    ├── launch/
   │    │    ├── maps/
   │    │    ├── rviz/
   │    │    ├── param/
   │    │    └── package.xml
   │    ├── autovehicle_description/     (Modelo URDF/XACRO, malhas 3D, RViz)
   │    │    ├── urdf/
   │    │    ├── meshes/
   │    │    └── package.xml
   │    ├── autovehicle_bringup/         (Launch de inicialização)
   │    │    └── package.xml
   │    ├── autovehicle_simulation/      (Simulação)
   │    │    └── package.xml
   │    ├── autovehicle_scripts/         (Scripts Python de navegação)
   │    │    └── src/
   │    │        ├── navigate_goal.py
   │    │        ├── dist_estimator_odom.py
   │    │        ├── odom2path.py
   │    │        └── primitive_cmd_vel.py
   │    └── hello_world/                 (Pacote de teste ROS)
   │        └── src/
   │            ├── talker.cpp / talker.py
   │            └── listener.cpp / listener.py
   ├── build/                            (Build catkin)
   ├── devel/                            (Desenvolvimento catkin)
   ├── install/                          (Instalação catkin)
   ├── frames.gv                         (Grafo de frames TF)
   ├── frames.pdf                        (Grafo de frames TF em PDF)
   ├── images/infnet.png                 (logo Infnet)
   ├── .catkin_workspace                 (Marcador de workspace catkin)
   └── README.md
```

## Começo rápido (desenvolvimento)

### Pré-requisitos

- ROS Noetic instalado (http://wiki.ros.org/noetic/Installation/Ubuntu)
- Arduino IDE com pacote ESP32
- Bibliotecas Arduino: Robojax_L298N_DC_motor, Ultrasonic, Adafruit_VL53L0X, ESP32_ISR_Servo

### Compilação ROS (Catkin)

```bash
cd autonomous-vehicle
catkin_make
source devel/setup.bash
```

### Execução

```bash
# Inicializar bringup
roslaunch autovehicle_bringup autovehicle_bringup.launch

# Executar SLAM
roslaunch autovehicle_slam autovehicle_slam.launch

# Executar navegação
roslaunch autovehicle_navigation autovehicle_navigation.launch
```

### Firmware ESP32

Abrir `src/autovehicle_control/src/firmware/autovehicle.ino` na Arduino IDE e fazer upload para o ESP32.

## Erros e solicitações de recursos

Tem um bug ou uma solicitação de recurso? Abra um novo problema no repositório.

## Contribuição

Este é um projeto acadêmico individual. Contribuições externas não são esperadas.

## Criador

**Criador**

- Alexander Vieira da Silva

## Agradecimentos

Obrigado por consultar, divulgar ou contribuir.

## Direitos e licença

Código e documentação com copyright 2021 do autor.

Licenciado sob a MIT License. Veja o arquivo `LICENSE` para mais detalhes.
