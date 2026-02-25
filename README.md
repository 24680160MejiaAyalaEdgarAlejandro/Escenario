#🚀 Graficación: Escenarios Virtuales Animados 🎬
---
##🎨 De Líneas de Comando a Mundos Tridimensionales
---
Bienvenido al repositorio de Graficación. Aquí el código cobra vida y forma en el espacio 3D. En esta unidad, exploramos el ecosistema de la API de Blender 5.0 para transformar simples scripts de Python en escenarios complejos y animaciones cinemáticas.
---
### 🛠️ Tecnologías y Entorno
![Git Bash](https://img.shields.io/badge/Git%20Bash-F05032?style=for-the-badge&logo=git&logoColor=white) 
![Blender](https://img.shields.io/badge/Blender-%23F5792A.svg?style=for-the-badge&logo=blender&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) 

Lenguaje: Python 🐍                     
Software Core: Blender 5.0 (Motor de renderizado y modelado procedural)               
Sistema Operativo: Windows 11 🪟                  
Control de Versiones: Git & GitHub             

---

> [!IMPORTANT]
> **DISEÑO REACTIVO:**  El escenario utiliza el motor Eevee de Blender 5.0 para procesar materiales neón y sombras suavizadas en tiempo real durante el recorrido de la cámara.

##🔬 Análisis Modular del Código (Las 7 Partes Clave)

A continuación, se explica la arquitectura del sistema dividida en sus 7 componentes fundamentales:

1️⃣ Importación de Módulos y API de Blender

Para este proyecto requerimos el núcleo bpy para manipular la base de datos de Blender y math para los cálculos de curvatura y rotación.

```Python
import bpy
import math
```

2️⃣ Generación de Materiales Procedurales

Definimos una función que crea materiales directamente en la memoria de Blender, asignando colores RGB específicos para el estilo visual "Cyberpunk".

```Python
def crear_material(nombre, color_rgb):
    mat = bpy.data.materials.new(name=nombre)
    mat.diffuse_color = (color_rgb[0], color_rgb[1], color_rgb[2], 1.0)
    return mat
```

3️⃣ Limpieza Automatizada de la Escena

Garantizamos que cada ejecución del script sea en un lienzo limpio, eliminando cualquier rastro de mallas o cámaras previas.

Python
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()
4️⃣ Configuración del Viewport y Cámara
Instanciamos la cámara y la definimos como la vista activa de la escena, aplicando una rotación inicial en radianes.

```Python
bpy.ops.object.camera_add(location=(0, 0, 1.5), rotation=(math.radians(80), 0, 0))
camara = bpy.context.active_object
bpy.context.scene.camera = camara
```

5️⃣ Lógica de Construcción Sinusoidal

Utilizamos la función math.sin para calcular el desplazamiento en el eje X. Esto crea un pasillo que serpentea de forma orgánica en lugar de una línea recta.

```Python
desplazamiento_x = math.sin((i - 5) * frecuencia) * amplitud
```

6️⃣ Sistema de Animación (Keyframing)

Por cada bloque construido, insertamos fotogramas clave en la ubicación y rotación de la cámara. Esto crea el efecto de "vuelo" a través del pasillo.

```Python
camara.keyframe_insert(data_path="location", index=-1)
camara.keyframe_insert(data_path="rotation_euler", index=-1)
```

7️⃣ Iluminación y Finalización de Malla

Añadimos un plano de suelo escalado y una luz de punto con alta intensidad para generar contraste y sombras en el recorrido.

```Python
bpy.ops.object.light_add(type='POINT', location=(0, 10, 5))
luz.data.energy = 5000
```

📸 Código Completo Para Copiar

```Python
import bpy
import math

def crear_material(nombre, color_rgb):
    mat = bpy.data.materials.new(name=nombre)
    mat.diffuse_color = (color_rgb[0], color_rgb[1], color_rgb[2], 1.0)
    return mat

def generar_recorrido_animado():
    # 1. Limpieza
    bpy.ops.object.select_all(action='SELECT')
    bpy.ops.object.delete()

    # 2. Materiales
    mat_base = crear_material("GrisBase", (0.02, 0.02, 0.02))
    mat_neon = crear_material("NeonVibrante", (1.0, 0.0, 0.5))

    # 3. Parámetros
    largo, ancho_pasillo = 50, 4
    amplitud, frecuencia = 6, 0.15
    fotogramas_por_bloque = 5

    # 4. Cámara
    bpy.ops.object.camera_add(location=(0, 0, 1.5), rotation=(math.radians(80), 0, 0))
    camara = bpy.context.active_object
    bpy.context.scene.camera = camara

    # 5. Ciclo de construcción y animación
    for i in range(largo):
        pos_y = i * 2
        desplazamiento_x = math.sin((i - 5) * frecuencia) * amplitud if i > 5 else 0

        # Paredes
        bpy.ops.mesh.primitive_cube_add(location=(desplazamiento_x - ancho_pasillo, pos_y, 1))
        bpy.context.active_object.data.materials.append(mat_neon if i % 2 == 0 else mat_base)
        
        bpy.ops.mesh.primitive_cube_add(location=(desplazamiento_x + ancho_pasillo, pos_y, 1))
        bpy.context.active_object.data.materials.append(mat_base)

        # Animación de Cámara
        frame_actual = i * fotogramas_por_bloque
        bpy.context.scene.frame_set(frame_actual)
        camara.location = (desplazamiento_x, pos_y - 2, 1.2)
        camara.rotation_euler[2] = math.sin((i - 4) * frecuencia) * -0.5
        camara.keyframe_insert(data_path="location", index=-1)
        camara.keyframe_insert(data_path="rotation_euler", index=-1)

    # 6. Suelo
    bpy.ops.mesh.primitive_plane_add(location=(0, largo, 0))
    suelo = bpy.context.active_object
    suelo.scale = (20, largo * 2, 1)
    suelo.data.materials.append(mat_base)

    # 7. Luz
    bpy.ops.object.light_add(type='POINT', location=(0, 10, 5))
    bpy.context.active_object.data.energy = 5000

generar_recorrido_animado()
```
#🎞️ Anexo imagen del escenario

<img width="356" height="388" alt="image" src="https://github.com/user-attachments/assets/42e4b679-89a7-495a-9f90-2a126b186c53" />

# Anexo imagen del escenario con la camara 
 
 <img width="1105" height="533" alt="image" src="https://github.com/user-attachments/assets/1a108361-68f9-466f-86fa-d96eb0544804" />
<img width="1111" height="563" alt="image" src="https://github.com/user-attachments/assets/09685987-d25c-4b54-9969-748bb1593f1e" />

---
Conclusión: La integración de Python en Blender 5.0 nos permite pasar de modelos estáticos a experiencias cinemáticas interactivas. Este flujo de trabajo es la base para el desarrollo 
de simuladores, visualización de datos 3D y arte generativo profesional.






