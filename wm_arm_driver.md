# Décharge
Cette documentation à été rédigé par rétro ingénierie du code existant. Des erreurs d'interprétations peuvent donc s'y trouver.

# Informations générales
wm_arm_driver sert d’enveloppe(wrapper) pour l'API du bras JACO de Kinova.

# Fichier importants
## wm_arm.cpp
Fichier où est défini la classe "wmArm".

## wm_arm_driver_node.cpp

## execute_plan_action_server.cpp

# la classe wmArm
Cette classe englobe le contrôle du bras.  

## Méthodes
#### stopControlService
Relâche le contrôle du bras.  
Reçois:  
* `wm_arm_msgs::stopArmControl::Request&`
* `wm_arm_msgs::stopArmControl::Response&`

Retourne:
* `rien`

#### startControlService
Prend le contrôle du bras.
Reçois:  
* `wm_arm_msgs::startArmControl::Request&`
* `wm_arm_msgs::startArmControl::Response&`

Retourne:
* `rien`  

#### homeArmService
Envoi le bras au home.  
Reçois:
* `wm_arm_msgs::homeArm::Request&`
* `wm_arm_msgs::homeArm::Response&`

Retourne:
* `rien`

#### recoverTorqueFaultService
Méthode incomplète. Vas présumément permettre de corriger des erreurs.  
Reçois:
* `wm_arm_msgs::recoverTorqFault::Request&`
* `wm_arm_msgs::recoverTorqFault::Response&`

Retourne:
* `rien`  

#### armStatusService
Méthode incomplète. Vas présumément permettre d'obtenir un message de statu du bras.  
Reçois:
* `wm_arm_msgs::armStatus::Request&`
* `wm_arm_msgs::armStatus::Response&`

Retourne:
* `rien`  

#### computeBasePlanService
Envoi une demande de plan de trajectoire de la base du robot à moveit.
Seul les commandes cartésiennes sont accepté.  
Reçois:
* `wm_arm_msgs::computePlan::Request&`
* `wm_arm_msgs::computePlan::Response&`

Retourne:
* `bool`  

#### computeManipulatorPlanService
Envoi une demande de plan de trajectoire de l'effecteur du robot à moveit.
Pour l'instant, seul les espaces de planifications cartésiens sembles êtres supportées.  
Reçois:
* `wm_arm_msgs::computePlan::Request&`
* `wm_arm_msgs::computePlan::Response&`

Retourne:
* `bool`  

#### torqueCallback
Essaye d'obtenir les valeurs de couple des joints.
Si le couple dépasse la valeur maximale, le contrôle du bras est relâché.  
Reçois:
* ros::TimerEvent&

Retourne:
* `rien`

#### positionCallback
Tente d'obtenir les angles des joints en tenant compte des valeurs d'offset.
Reçois:
* `ros::TimerEvent&`

Retourne:
* `sensor_msgs::JointState`  

#### recoverTorqueFault
Méthode incomplète. Vas permettre de rattraper les erreurs de couple en éloignant le bras de l'obstacle par incrément.  
Reçois:
* `rien`

Retourne:
* `int`  

#### computeBasePlan  
Reçois:
* `geometry_msgs::PoseStamped&`
* `moveit::planning_interface::MoveGroup::Plan&`

Retourne:
* `bool`


#### computeManipulatorPlan  
Reçois:
* `geometry_msgs::PoseStamped&`
* `moveit::planning_interface::MoveGroup::Plan&`

Retourne:
* `bool`  

#### computeManipulatorPlan  
Reçois:
* `std::vector<double>&`
* `moveit::planning_interface::MoveGroup::Plan&`

Retourne:
* `bool`  

# Références
## Kinova JacoAPI Documentation:
<http://www.ee.oulu.fi/~sunday/jaco/JacoAPI_ProgrammingGuide.pdf>