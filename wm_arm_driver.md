# Décharge
Cette documentation à été rédigé par rétro ingénierie du code existant. Des erreurs d'interprétations peuvent donc s'y trouver.

# Informations générales
wm_arm_driver sert d’enveloppe(wrapper) a l'API kinova_arm_driver du modèle de bras JACO de Kinova.

# Fichier importants
## wm_arm.cpp
Fichier où est défini la classe "wmArm".

## wm_arm_driver_node.cpp

## execute_plan_action_server.cpp

# la classe wmArm
Cette classe englobe le contrôle du bras.
## Méthodes
Les méthodes de "wmArm" sont:
### stopControlService
#### description:
Relâcher le contrôle du bras.
### startControlService
Prendre le contrôle du bras.
### homeArmService
### recoverTorqueFaultService
### armStatusService
### computeBasePlanService
### computeManipulatorPlanService
### torqueCallback
### positionCallback
### recoverTorqueFault
### computeBasePlan
### computeManipulatorPlan
### computeManipulatorPlan

# Références
## Kinova API Documentation:
file:///opt/kinova/GUI/html/index.html