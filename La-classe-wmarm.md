## Description
Cette classe englobe la plupart des contrôles du bras.  

## Méthodes
### wmarm::stopControlService
Service qui relâche le contrôle du bras.
##### Reçois:  
* [`wm_arm_msgs::stopArmControl::Request&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/stopArmControl.srv)
* [`wm_arm_msgs::stopArmControl::Response&`
](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/stopArmControl.srv)

##### Retourne:
* `void`

### wmArm::startControlService
Service qui prend le contrôle du bras.
##### Reçois:  
* [`wm_arm_msgs::startArmControl::Request&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/startArmControl.srv)
* [`wm_arm_msgs::startArmControl::Response&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/startArmControl.srv)

##### Retourne:
* `void`  

### wmArm::homeArmService
Envoi le bras au home.  
##### Reçois:
* [`wm_arm_msgs::homeArm::Request&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/homeArm.srv)
* [`wm_arm_msgs::homeArm::Response&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/homeArm.srv)

##### Retourne:
* `void`

### wmArm::recoverTorqueFaultService
Méthode incomplète. Vas présumément permettre de corriger des erreurs.  
##### Reçois:
* [`wm_arm_msgs::recoverTorqFault::Request&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/recoverTorqFault.srv)
* [`wm_arm_msgs::recoverTorqFault::Response&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/recoverTorqFault.srv)

##### Retourne:
* `void`  

### wmArm::armStatusService
Méthode incomplète. Vas présumément permettre d'obtenir un message de statu du bras.  
##### Reçois:
* [`wm_arm_msgs::armStatus::Request&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/armStatus.srv)
* [`wm_arm_msgs::armStatus::Response&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/armStatus.srv)

##### Retourne:
* `void`  

### wmArm::computeBasePlanService
Envoi une demande de plan de trajectoire de la base du robot à moveit.
Seul les commandes cartésiennes sont accepté.  
##### Reçois:
* [`wm_arm_msgs::computePlan::Request&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/computePlan.srv)
* [`wm_arm_msgs::computePlan::Response&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/computePlan.srv)

##### Retourne:
* Un `bool` toujours vrai  

### wmArm::computeManipulatorPlanService
Envoi une demande de plan de trajectoire de l'effecteur du robot à moveit.
Pour l'instant, seul les espaces de planifications cartésiens sembles êtres supportées.  
##### Reçois:
* [`wm_arm_msgs::computePlan::Request&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/computePlan.srv)
* [`wm_arm_msgs::computePlan::Response&`](https://github.com/WalkingMachine/sara_commun/blob/face_recognition/wm_arm_msgs/srv/computePlan.srv)

##### Retourne:
* Un `bool` toujours vrai  

### wmArm::torqueCallback
Essaye d'obtenir les valeurs de couple des joints.
Si le couple dépasse la valeur maximale, le contrôle du bras est relâché.  
##### Reçois:
* [`ros::TimerEvent&`](http://wiki.ros.org/roscpp/Overview/Timers) Message de déverminage temporel (n'est pas utilisé)

##### Retourne:
* `void`

### wmArm::positionCallback
Tente d'obtenir les angles des joints en tenant compte des valeurs d'offset.
Publie un `sensor_msgs::JointState` contenant les positions des joints.
##### Reçois:
* [`ros::TimerEvent&`](http://wiki.ros.org/roscpp/Overview/Timers) Message de déverminage temporel (n'est pas utilisé)

##### Retourne:
* `void`

### wmArm::recoverTorqueFault
Méthode incomplète. Vas permettre de rattraper les erreurs de couple en éloignant le bras de l'obstacle par incréments successifs.  
##### Reçois:
* `void`

##### Retourne:
* `int`  

### wmArm::computeBasePlan  
##### Reçois:
* `geometry_msgs::PoseStamped&`
* `moveit::planning_interface::MoveGroup::Plan&`

##### Retourne:
* `bool`


### wmArm::computeManipulatorPlan  
##### Reçois:
* `geometry_msgs::PoseStamped&`
* `moveit::planning_interface::MoveGroup::Plan&`

##### Retourne:
* `bool`  

### wmArm::computeManipulatorPlan  
##### Reçois:
* `std::vector<double>&`
* `moveit::planning_interface::MoveGroup::Plan&`

##### Retourne:
* `bool`  

## Références
<https://github.com/WalkingMachine/sara_robot/blob/master/wm_arm_driver/src/wm_arm.cpp>