XIV. — La raison et la logique sont des facultés qui se suffisent à elles-mêmes, et aux opérations qui en relèvent" (Pensées pour moi-même Marc Aurèle 121 - 180 )

#  Ecrire une factorielle en style 

# Structuré :
![image info](./image-struct.png)
# Récursif :
![image info](./image-recursif.png)
# Fonctionnel :
![image info](./image-reduce.png)
# Par contraintes ou programmation logique :
![image info](./image-prog.png)

explication:
 
fact(5,120) :- fact(4,24) 

et 120 = 24*5 fact(4,24) :- fact(3,6) 

et 24 = 6*4 fact(3,6) :- fact (2,2) 

et 6 = 2*3 fact(2,2) :- fact(1,1) 

et 2 = 1*2 fact(1,1).

et hop on tombe sur le prédicat sans argument "." , dit en anglais "cut" et en français "coupe-choix" on termine ici.

# en assembleur i86 
![image info](./image-asm.png)



