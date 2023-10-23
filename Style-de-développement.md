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



sources :

Marseille début des années 70 : allons ![image info](./image-om.png) 

- "Alain Colmerauer had developed and implemented Prolog for the
purpose of parsing natural language—Prolog’s clauses were intended initially as context-free
grammar rules" (Roussel, 1975; Colmerauer et al., 1973). ( extract from "AI a modern approach Russell/Norvig" : The book does not say explicitly that Colmerauer is the creator of the Prolog language)

- Mon livre de cours Prolog de l'époque : Colmerauer, A., Kanoui, H., Pasero, R., and Roussel, P. (1973). Un système de communication homme–machine en Français. Rapport, Groupe d’Intelligence
Artificielle, Université d’Aix-Marseille II.

Annexe sur le calcul fonctionnel:

- Sur le fonctionnel : “ It is better to have 100 functions operate on one data structure than 10 functions on 10 data structures “ Alan Jay Perlis (scientifique américain Prix Turing 1966)

-  Le lambda-calcul qui formalise le concept de fonction et d’application fut inventé par Alonzo Church dans les années 1930

- C'est l'opérateur lambda que l'on retrouve en python et en lisp/clojure La fonction qui à x associe f(x) est notée x.x
![image info](./image-lambda.png)

- L’emploi du symbole grec lambda est là pour indiquer que cette fonction n’est pas nommée Exemple : la fonction qui à x associe x+2 est noté x.x+2
Lisp (1958), Scala (2003), Clojure (2007) et F# (Microsoft, 2005) sont des langages basé sur le lambda-calcul - : Exemple: la fonction qui à x associe x+2 se code comme suit en clojure : (fn [x] (+ 2 x))
Clojure est un Lisp porté sur la machine virtuelle java