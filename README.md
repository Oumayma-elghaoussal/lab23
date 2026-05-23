# lab23 : Développement Android avec JNI (Java Native Interface)


Présentation
Dans ce laboratoire, l’objectif est de construire une application Android nommée JNIDemo capable de communiquer avec 
du code natif C++ via JNI. L’application appellera plusieurs fonctions natives, enverra des paramètres Java vers C++, 
récupérera des résultats calculés côté natif, et apprendra à gérer correctement le chargement de la bibliothèque partagée .so.
Ce lab permet aussi de comprendre pourquoi JNI est encore utilisé dans les applications modernes : calcul intensif, 
réutilisation de bibliothèques C/C++, encapsulation d’algorithmes sensibles, traitement temps réel, ou ajout de couches de résistance au reverse engineering. 
JNI reste une interface “raisonnablement efficace”,
mais Android recommande de limiter les allers-retours Java/native et de garder l’API JNI propre et bien organisée.


Créer le projet Android avec support C++ 


<img width="1352" height="880" alt="image" src="https://github.com/user-attachments/assets/8bb36fac-531c-43bf-8c67-fcc2b13ee057" />


<img width="1248" height="1025" alt="image" src="https://github.com/user-attachments/assets/b264ff0e-65ab-4b22-ae09-76a31be81059" />


