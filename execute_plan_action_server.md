1. ## Description  
Execute_plan_action_server est un service qui reçoit un [moveit_msgs/RobotTrajectory](http://docs.ros.org/jade/api/moveit_msgs/html/msg/RobotTrajectory.html) et l'applique au bras.
Sa rétroaction représente le nombre de mouvements (FIFO) restants.
Si ce nombre atteint 0, un bool est envoyé en réponse pour signifier un mouvement réussit.

1. ## Méthodes  



1. ## Référence  
<http://wiki.ros.org/actionlib>  
<https://github.com/WalkingMachine/sara_robot/blob/master/wm_arm_driver/src/execute_plan_action_server.cpp>  
<https://github.com/WalkingMachine/sara_commun/blob/master/wm_arm_msgs/action/executePlan.action>  
<http://docs.ros.org/jade/api/moveit_msgs/html/msg/RobotTrajectory.html>  