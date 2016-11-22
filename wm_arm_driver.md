# Décharge
Cette documentation à été rédigé par rétro ingénierie du code existant. Des erreurs d'interprétations peuvent donc s'y trouver.

# Informations générales
wm_arm_driver sert d’enveloppe(wrapper) a l'API kinova_arm_driver du modèle de bras JACO de Kinova.

# Fichier importants
## wm_arm.cpp
Fichier où est défini la classe "wmArm". Celle ci englobe le contrôle du bras.
### Les méthodes de "wmArm" sont:
* stopControlService
* startControlService
* homeArmService
* recoverTorqueFaultService
* armStatusService
* computeBasePlanService
* computeManipulatorPlanService
* torqueCallback
* positionCallback
* recoverTorqueFault
* computeBasePlan
* computeManipulatorPlan
* computeManipulatorPlan


## wm_arm_driver_node.cpp

## execute_plan_action_server.cpp


# Utilisation
Cette section n'a pas encore été rédigé.


# Détails techniques
Cette section n'a pas encore été rédigé.


# Références
## Kinova API Documentation:
file:///opt/kinova/GUI/html/index.html