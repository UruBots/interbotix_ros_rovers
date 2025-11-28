# locobot_mapping

Paquete ROS 2 Humble para ejecutar SLAM con Cartographer en el robot LoCoBot WX250s.

## 🤖 Hardware Soportado

- **RPLIDAR A3** - Sensor láser (25m max range) publicando en `/scan`
- **RealSense D435** - Cámara con IMU publicando en `/camera/imu`
- **Odometría** - Publicada en `/odom`

## 📦 Instalación

### Dependencias

Asegurate de tener instalado Cartographer:

```bash
sudo apt update
sudo apt install ros-humble-cartographer ros-humble-cartographer-ros
```

### Compilación

```bash
cd ~/interbotix_ros_rovers
colcon build --packages-select locobot_mapping
source install/setup.bash
```

## 🚀 Uso

### 1. Levantar el Robot

Primero, asegurate de que tu robot esté publicando los topics necesarios:

```bash
# Verificar que los topics estén activos
ros2 topic list | grep -E "(scan|imu|odom)"
```

Deberías ver:
- `/scan` - LaserScan del RPLIDAR A3
- `/camera/imu` - IMU del RealSense D435
- `/odom` - Odometría del robot

### 2. Lanzar Cartographer SLAM

```bash
ros2 launch locobot_mapping cartographer_locobot.launch.py
```

Este comando lanza:
- **Cartographer node** - Motor de SLAM
- **Occupancy grid node** - Generador de mapa de ocupación
- **RViz** - Visualización en tiempo real

### 3. Generar el Mapa

#### Paso a paso:

**a) Mover el robot**

Mueve el robot por el área que querés mapear. Podés usar:

```bash
# Teleoperación con teclado (si tenés el paquete)
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

O usar tu método preferido de control del robot.

**b) Monitorear el progreso**

En RViz vas a ver:
- El mapa construyéndose en tiempo real (gris = desconocido, blanco = libre, negro = obstáculo)
- El láser scan (puntos blancos)
- La trayectoria del robot (línea verde)
- Los submapas de Cartographer

**c) Finalizar la trayectoria**

Cuando termines de mapear, finalizá la trayectoria:

```bash
ros2 service call /finish_trajectory cartographer_ros_msgs/srv/FinishTrajectory "{trajectory_id: 0}"
```

**d) Guardar el mapa**

```bash
# Crear directorio para mapas si no existe
mkdir -p ~/maps

# Guardar el mapa
ros2 run nav2_map_server map_saver_cli -f ~/maps/mi_mapa
```

Esto genera dos archivos:
- `mi_mapa.pgm` - Imagen del mapa
- `mi_mapa.yaml` - Metadata del mapa

### 4. Guardar el estado de Cartographer (opcional)

Si querés guardar el estado completo de Cartographer para continuar después:

```bash
ros2 service call /write_state cartographer_ros_msgs/srv/WriteState "{filename: '${HOME}/maps/cartographer_state.pbstream'}"
```

## 📁 Estructura del Paquete

```
locobot_mapping/
├── README.md                            # Este archivo
├── package.xml                          # Dependencias del paquete
├── CMakeLists.txt                       # Configuración de compilación
├── launch/
│   └── cartographer_locobot.launch.py  # Launcher principal
└── config/
    ├── cartographer.lua                 # Configuración de Cartographer
    └── rviz_mapping.rviz               # Configuración de RViz
```

## ⚙️ Configuración

### Frames

El paquete asume la siguiente estructura de frames:

```
map
 └── odom
      └── base_link
           └── imu_link
```

### Topics

| Topic | Tipo | Descripción |
|-------|------|-------------|
| `/scan` | `sensor_msgs/LaserScan` | Datos del RPLIDAR A3 |
| `/camera/imu` | `sensor_msgs/Imu` | Datos de IMU del RealSense |
| `/odom` | `nav_msgs/Odometry` | Odometría del robot |
| `/map` | `nav_msgs/OccupancyGrid` | Mapa generado |

### Parámetros de Cartographer

Los parámetros principales en `config/cartographer.lua`:

- **Modo**: 2D SLAM
- **Tracking frame**: `imu_link`
- **Max range**: 25.0m (RPLIDAR A3)
- **Resolución**: 0.05m (5cm)
- **IMU**: Habilitada
- **Odometría**: Habilitada

## 🎯 Workflow Completo: Mapeo + Navegación

### Paso 1: Generar el Mapa con Cartographer

```bash
# Lanzar Cartographer para mapear
ros2 launch locobot_mapping cartographer_locobot.launch.py

# ... mover el robot por el entorno ...
# (usar teleop o tu método preferido)

# Finalizar la trayectoria cuando termines de mapear
ros2 service call /finish_trajectory cartographer_ros_msgs/srv/FinishTrajectory "{trajectory_id: 0}"

# Guardar el mapa
mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/mi_mapa
```

### Paso 2: Navegar con Nav2

Una vez que tengas el mapa guardado, podés usar el paquete `interbotix_xslocobot_nav` para navegación autónoma:

```bash
ros2 launch interbotix_xslocobot_nav xslocobot_nav2_bringup.launch.py \
  robot_model:=locobot_wx250s \
  use_slam_toolbox:=true \
  slam_toolbox_mode:=localization \
  map:=$HOME/maps/mi_mapa.yaml
```

### Paso 3: Enviar Goals de Navegación

**Opción 1: Desde RViz (recomendado)**
1. En RViz, hacé clic en **"2D Goal Pose"**
2. Hacé clic en el mapa donde querés que vaya el robot
3. Arrastrá para definir la orientación
4. El robot navegará automáticamente

**Opción 2: Desde línea de comandos**
```bash
ros2 topic pub --once /goal_pose geometry_msgs/msg/PoseStamped "
header:
  frame_id: 'map'
pose:
  position:
    x: 2.0
    y: 1.0
    z: 0.0
  orientation:
    w: 1.0"
```

> **Nota:** El paquete `interbotix_xslocobot_nav` ya está incluido en tu workspace y contiene toda la configuración de Nav2 optimizada para el LoCoBot.

## 🔧 Troubleshooting

### El mapa no aparece en RViz

1. Verificá que el topic `/scan` esté publicando:
   ```bash
   ros2 topic echo /scan --no-arr
   ```

2. Verificá el árbol de transformadas:
   ```bash
   ros2 run tf2_tools view_frames
   evince frames.pdf
   ```

3. Asegurate de que `imu_link` exista en tu URDF

### Mapa de mala calidad

- Movete más lento para que Cartographer tenga tiempo de procesar
- Asegurate de tener buenos loop closures (pasar por lugares ya mapeados)
- Ajustá los parámetros en `cartographer.lua` si es necesario

### IMU no se está usando

1. Verificá que la IMU esté publicando:
   ```bash
   ros2 topic echo /camera/imu
   ```

2. Verificá que el frame sea correcto en tu URDF
3. Asegurate de que los datos de IMU tengan covarianza válida

## 📊 Comandos Útiles

```bash
# Ver todos los topics de Cartographer
ros2 topic list | grep cartographer

# Ver el estado de los submapas
ros2 topic echo /submap_list

# Ver la lista de servicios disponibles
ros2 service list | grep cartographer

# Monitorear el uso de CPU/memoria
top -p $(pgrep cartographer)
```

## 📝 Notas

- El paquete está configurado para **uso en robot real** (`use_sim_time: false`)
- Si querés usar en simulación, cambiá el parámetro en el launch file
- La configuración está optimizada para el LoCoBot WX250s con RPLIDAR A3
- Para mejores resultados, asegurate de que tu robot tenga buena odometría

## 🆘 Soporte

Para problemas o preguntas:
1. Revisá la [documentación de Cartographer](https://google-cartographer-ros.readthedocs.io/)
2. Verificá los logs: `ros2 launch locobot_mapping cartographer_locobot.launch.py --screen`
3. Revisá el árbol de TF: `ros2 run tf2_tools view_frames`

## 📄 Licencia

Apache 2.0
