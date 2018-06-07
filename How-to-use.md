En tu workspacee debes de tener tambíen la carpeta del Firmware y supongo que también la de utils.

En un primer terminal

`roslaunch uav_abstraction_layer test_server.launch`

En un segundo terminal

`roslaunch arm_description heca_positioner_gripper_controllers.launch` 

Ahora puedes usar la arm_tester_gui para mover los brazos o simplemente publicando por consola:

`rostopic pub -1 /aeroarms/left/arm_1_joint_position_controller/command std_msgs/Float64 "data: 0.5"`

Te recomendaria que aplicaras pequeñas posiciones porque la plataforma (invisible) que mantiene al dron en pie es inestable. Para verla, simplemente activa la visualización del modelo de colisiones en gazebo:
En el panel superior:

view->Collisions

Cuando arrancas los controladores con el segundo roslaunch que te he puesto, ya puedes poner el uav a volar, 

`rosservice call /uav_1/ual/take_off "height: 3.0 blocking: false"`




