##Projet POO

import numpy as np
import random
from abc import ABC, abstractmethod

class De:
    def __init__(self, seed=None): #le hasard est différent à chaque lancer puisque seed=None
        self._hasard= random.Random(seed)
        self._resultat = 0

    @property
    def resultat (self):
        return self._resultat

    def lancer(self, nombre_des, joueur : 'Joueur'):
        """Lance 1 ou 2 dés à 6 faces et renvoie la liste des résultats."""
        self._resultat = 0
        self._Tour_bonus = False
        if nombre_des not in (1, 2):
            print("Le nombre de dés doit être 1 ou 2.")
        for _ in range(nombre_des):
            d = self._hasard.randint(1, 6)
            if self._resultat == d :
                self._Tour_bonus = True
                print("Vous avez fait un double")
            self._resultat += d
        return [self._resultat,self._Tour_bonus]

class Monuments:
    def __init__(self,nom:str,cout:int):
        self._nom:str=nom
        self._cout:int=cout

    @property
    def nom(self):
      return self._nom

    @property
    def cout(self):
      return self._cout

    def obtenu(self, joueur: 'Joueur'):
        if self._nom in joueur._list_monuments:
            return(True)

class Gare (Monuments):
    def __init__(self):
        super().__init__("Gare",4)

class Centre_commercial (Monuments):
    def __init__(self):
        super().__init__("Centre commercial",10)

class Parc_dattraction (Monuments):
    def __init__(self):
        super().__init__("Parc d'attraction",16)

class Tour_radio (Monuments):
    def __init__(self):
        super().__init__("Tour radio",22)

class Affichage:
    def __init__(self):
        pass 
    
    def aff_compte(self,nom,argent):
        print (f"{nom} argent : {argent}")
        print()
        
    def aff_payerl(self,autre,argent,proprio,etab):
        print(f"{autre} paye {argent} à {proprio} à cause de l'établissement {etab}" )
        print()
        
    def aff_gain(self,nom,etab,argent):
        print(f"l'établissement {etab} à rapporter à {nom} {argent} pièces")
        print()
    
    def question_Y_N(self,question):
        R = -1
        while not (R == "Y" or R == "N"):
            R = input(question)
            if not (R == "Y" or R == "N"):
                print("Ce n'est pas une réponse proposé, essayez encore")
        return(R)
    
    def question_choix(self,question,a,b):
        R=-2
        while not (a<= R <=b):
            reponse = input(question)
            if reponse.isdigit():
                R = int(reponse)
            if not (a<= R <=b):
                print("Ce n'est pas une réponse proposé, essayez encore")

    def aff_echange(self, proprietaire, proprio_etab, autre, autre_etab):
        print(f"{proprietaire} échange {proprio_etab} contre {autre_etab} de {autre}")
        print()

class Joueur:
    def __init__(self,nom:str,IA:bool):
        self._nom:str=nom
        self._argent:int=1000
        self._list_monuments_acquis:list=[]
        self._list_etablissements_acquis:list={}  #rajouter deux établissements de base
        self._nombre_dés:int=1
        self._IA:bool=IA


    @property
    def nom(self):
        return(self._nom)


    @property
    def argent(self):
        return(self._argent)


    def gagnant(self): #renvoie True si le joueur a gagné la partie, False sinon
        return len(self._list_monuments_acquis)==4

    @property
    def list_monuments_acquis(self):
        return self._list_monuments_acquis

    @property
    def list_etablissements_acquis(self):
        return self._list_etablissements_acquis

    def possede_monuments(self, monuments :Monuments ):
        for m in self.list_monuments_acquis :
            if m == monuments :
                return True
        return False
    
    def ajouter_etablissement (self , etab : 'Etablissement'):
        if etab.nom in self._list_etablissements_acquis :
            self._list_etablissements_acquis[etab.nom][1]+=1
        else :
            self._list_etablissements_acquis[etab.nom] = [etab, 1]

    def retire_etablissement (self, nom :str ):
        etab , qte = self.list_etablissements_acquis[nom]
        if qte == 1 :
            del self._list_etablissements_acquis[nom]
        else :
            self._list_etablissements_acquis[nom][1] -= 1
   
    def compte_categ (self , categorie : str):
        n = 0
        for etab , qte in self.list_etablissements_acquis.values() :
            if etab.categorie == categorie :
                n += qte
        return n

    def etablissement_echangeable (self):
        etab_dispo = []
        for etab , qte in self._list_etablissements_acquis.values() :
            if etab.couleur != "violet" :
                etab_dispo.append(etab)
        return (etab_dispo)

    def acheter (self, etab : 'Etablissement' , plateau : 'Plateau'):
        if self._argent < etab.cout :
            print("Pas assez d'argent")
        elif etab.nombre_ex==0:
            raise ValueError("Cet établissement n'est plus disponible")
        elif etab._couleur == "violet" and etab.nom in self._list_etablissements_acquis:
            print("Vous ne pouvez avoir qu'un exemplaire")
        else:
            self.payer(etab._cout)
            etab.nbr_ex(etab.nombre_ex-1)
            self.ajouter_etablissement(etab)

    def acheter_monuments(self, monuments: Monuments):
        if self.possede_monuments(monuments) :
            print(f"Vous possedez déjà {monuments.nom}")
        if self._argent < monuments._cout :
            print("Vous n'avez pas assez d'argent")
        else :
            self.payer(monuments.cout)
            self.list_monuments_acquis.append(monuments)

    def paie (self,montant : int):
        self._argent += montant

    def payer (self, montant : int) :
        if self._argent < montant :
            print("pas assez d'argent")
        else :
            self._argent -= montant

    def payer_limite(self, montant : int) :
        pay_max = min(self._argent, montant)
        self._argent-= pay_max
        return pay_max


class Etablissement:
    liste_couleur = ["bleu","vert","rouge","violet"]
    liste_categorie = ["champs","ferme","magasin","cafe","nature","usine","marche","ville"]
    def __init__(self,nom:str,cout:int,valeur:int,couleur:str,categorie:str,rapport:int,nombre_ex:int):
        self._nom:str = nom
        self._cout:int = cout
        self._valeur:int = valeur
        self._couleur:str = couleur
        self._categorie:str = categorie
        self._rapport:int = rapport
        self._nombre_ex:int = nombre_ex

    @property
    def nom(self):
        return self._nom

    @property
    def cout(self):
        return(self._cout)

    @property
    def valeur(self):
        return(self._valeur)

    @property
    def couleur(self):
        return(self._couleur)

    @property
    def categorie(self):
        return(self._categorie)

    @property
    def rapport(self):
        return(self._rapport)

    @property
    def nombre_ex(self):
        return(self._nombre_ex)

    def nbr_ex(self,nombre_exemplaire):
        self._nombre_ex=nombre_exemplaire

    def gain (self , proprietaire: Joueur):
        montant = self._rapport
        if self._categorie in ("magasin", "cafe") and proprietaire.possede_monuments("Centre Commercial"):
            montant +=1
        return montant


    def activer(self, proprietaire: Joueur, joueur_actif: Joueur, plateau: "Plateau", resultat_de: int):
        if self._couleur == "vert" and proprietaire is joueur_actif:
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de:
                    montant = self.gain(proprietaire)
                    self.gain
                    joueur_actif.paie(montant)
                    print(f"l'etablissement {self._nom} vous à rapporter {montant} pièces")
                    print()

        if self._couleur == "bleu"  :
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de:
                    montant = self.gain(proprietaire)
                    proprietaire._argent += montant
                    print(f"l'etablissment {self.nom} à rapporter à {proprietaire.nom} {montant} pièces")
                    print()

        if self._couleur == "rouge" and proprietaire is not joueur_actif:
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de :
                    montant = joueur_actif.payer_limite(self.gain(proprietaire))
                    proprietaire._argent += montant
                    print(f"{joueur_actif.nom} à perdu {montant} pièces à cause du {self.nom}")
                    print(f"l'etablissement {self._nom} à rapporter à {proprietaire.nom} {montant} pièces")
                    print()

        elif self._couleur == "violet" and proprietaire is joueur_actif :
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de :
                     self.activer_violet(proprietaire,plateau)

    def activer_violet(self, propriétaire : "Joueur",plateau: 'Plateau'): #abstract method ?
        pass

class Champs_de_ble(Etablissement):
    def __init__(self):
        super().__init__("Champsdeble",1,[1],"bleu","champs",1,6)

class Ferme(Etablissement):
    def __init__(self):
        super().__init__("Ferme",1,[2],"bleu","ferme",1,6)

class Boulangerie(Etablissement):
    def __init__(self):
        super().__init__("Boulangerie",1,[2,3],"vert","magasin",1,6)

class Cafe(Etablissement):
    def __init__(self):
        super().__init__("Cafe",2,[3],"rouge","cafe",1,6)

class Superette(Etablissement):
    def __init__(self):
        super().__init__("Superette",2,[4],"vert","magasin",3,6)

class Foret(Etablissement):
    def __init__(self):
        super().__init__("Foret",3,[5],"bleu","nature",1,6)

class Fromagerie(Etablissement):
    def __init__(self):
        super().__init__("Fromagerie",5,[7],"vert","usine",3,6)
    
    def gain (self,  proprietaire: Joueur):
        exemplaire = proprietaire.compte_categ("ferme")     
        montant = exemplaire * self._rapport
        return montant

class Fabrique_de_meubles(Etablissement):
    def __init__(self):
        super().__init__("Fabriquedemeubles",3,[8],"vert","usine",3,6)

    def gain (self,  proprietaire: Joueur):
        exemplaire = proprietaire.compte_categ("nature")     
        montant = exemplaire * self._rapport
        return montant

class Mine(Etablissement):
    def __init__(self):
        super().__init__("Mine",6,[9],"bleu","nature",5,6)

class Restaurant(Etablissement):
    def __init__(self):
        super().__init__("Restaurant",3,[9,10],"rouge","cafe",2,6)

class Verger(Etablissement):
    def __init__(self):
        super().__init__("Verger",3,[10],"bleu","champs",3,6)

class Marche_de_fruits_et_legumes(Etablissement):
    def __init__(self):
        super().__init__("Marchedefruitsetlegumes",2,[11,12],"vert","marche",2,6)

    def gain (self,  proprietaire: Joueur):
        exemplaire = proprietaire.compte_categ("champs")     
        montant = exemplaire * self._rapport
        return montant

class Centre_d_affaires(Etablissement):
    def __init__(self):
        super().__init__("Centred'affaires",8,[6],"violet","ville",0,4)

    def activer_violet(self, proprietaire : "Joueur",plateau: 'Plateau'):
        n=0
        mes_etablissements = proprietaire.etablissement_echangeable()
        autre_l = [j for j in plateau.list_joueurs() if j is not proprietaire and  len(j.etablissement_echangeable())>0]
        if len(mes_etablissements) == 0 :
            print("Vous n'avez pas de cartes échangeable")
            return
        elif len(autre_l) == 0 :
            print("Il n'y a pas de cartes échangeable")
            return
        for k in range(len(mes_etablissements)):
            print(f"{k+1} : {mes_etablissements[k].nom}")
        P = input("Voulez vous échanger un établissement, (Y or N)")
        if P == "N" :
            return
        R = -1 
        while not (1 <= R <= len(mes_etablissements)):
            reponse = input("Quel établissement voulez-vous échanger ? Dites son numéro.")
            if reponse.isdigit():
                R = int(reponse)
            if not (1 <= R <= len(mes_etablissements)):
                print("Ce n'est pas une réponse proposé, essayez encore")
        print ("Quel Joueur souhaitez vous voler")
        for autre in plateau.list_joueurs() :
            if autre is not proprietaire:
                Liste = []
                n += 1
                autre_echange = autre.etablissement_echangeable()
                for k in range (len(autre_echange)):
                    Liste.append(autre_echange[k].nom)
                print(f"{n} : {autre.nom} {Liste}")
        N = -2 
        while not (1 <= N <= len(autre_echange)):
            reponse = input("Dites son numéro.") 
            if reponse.isdigit():
                N = int(reponse)
            if not (1 <= N <= len(autre_echange)):
                print("Ce n'est pas une réponse proposé, essayez encore")
        J = plateau.list_joueurs()[N-1]
        for j in range (len(J.etablissement_echangeable())):
            print(f"{j+1} : {J.etablissement_echangeable()[j].nom}")
        E = -4 
        while not (1 <= E <=len(J.etablissement_echangeable()) ):
            reponse = input("Quel établissement voulez-vous prendre ? Dites son numéro.")
            if reponse.isdigit():
                E = int(reponse)
            if not (1 <= E <=len(J.etablissement_echangeable())):
                print("Ce n'est pas une réponse proposé, essayez encore")
        mon_etablissement = mes_etablissements[R-1]
        autre_joueur = autre_l[N-1]
        autre_carte = autre_joueur.etablissement_echangeable()
        autre_etablissement = autre_carte[E-1]
        proprietaire.retire_etablissement(mon_etablissement.nom)
        autre_joueur.retire_etablissement(autre_etablissement.nom)
        proprietaire.ajouter_etablissement(autre_etablissement)
        autre_joueur.ajouter_etablissement(mon_etablissement)
        print(f"{proprietaire.nom} échange {mon_etablissement.nom} contre {autre_etablissement.nom} de {autre_joueur.nom}")
        print()

class Stade(Etablissement):
    def __init__(self):
        super().__init__("Stade",6,[6],"violet","ville",2,4)
    
    def activer_violet(self, proprietaire, plateau):
        for autre in plateau.list_joueurs(): 
            if autre is not proprietaire:
                montant = autre.payer_limite(self._rapport)
                proprietaire.paie(montant)
                print(f"{autre.nom} paye {montant} à {proprietaire.nom}")
                print(f"{autre.nom} argent : {autre.argent}")
        print (f"{proprietaire.nom} argent : {proprietaire.argent}")

class Chaine_de_Television(Etablissement):
    def __init__(self):
        super().__init__("ChainedeTelevision",7,[6],"violet","ville",5,4)

    def activer_violet(self, proprietaire : "Joueur",plateau: 'Plateau'):
        autre_l = [j for j in plateau.list_joueurs() if j is not proprietaire]
        for k in range(len(autre_l)):
            print(f"{k+1} : {autre_l[k].nom} argent : {autre_l[k].argent}")
        C = -8 
        while not (1 <= C <= len(autre_l)):
            reponse = input("A quel joueur voulez-vous prendre de l'argent ? Dites son numéro.") 
            if reponse.isdigit():
                C = int(reponse)
            if not (1 <= C <= len(autre_l)):
                print("Ce n'est pas une réponse proposé, essayez encore")
        autre = autre_l[C-1]
        montant = autre.payer_limite(self._rapport)
        proprietaire.paie(montant)
        print(f"{autre.nom} à donné {montant} à {proprietaire.nom}")
        print(f"{autre.nom} argent : {autre.argent}")
        print(f"{proprietaire.nom} argent : {proprietaire.argent}")



class OrdreJoueurs:
    def __init__(self,joueurs):
        if not 2<= len(joueurs)<=4:
            raise ValueError("Il faut entre 2 et 4 joueurs")
        self._joueurs:list[str]=joueurs
        self._scores:dict[str,int]={}
        self._ordre:list[str]=[]

    def lancer_des(self):
        """Chaque joueur lance un dé"""
        for joueur in self._joueurs:
            score=random.randint(1,6)
            self._scores[joueur]=score
            print (f" {joueur.nom} obtient {score}")

    def a_des_egalites(self)->bool:
        """Renvoie True si au moins deux joueurs ont le meme score"""
        scores= list(self._scores.values())
        for score in scores:
            if scores.count(score)>1:
                return True
        return False

    def determiner_ordre(self)->list[str]:
        """Classe les joueurs par ordre décroissant; tout le monde relance en cas d'égalité"""
        self.lancer_des()
        while self.a_des_egalites():
            print("Egalité! Tout le monde relance")
            self.lancer_des()
        tries=sorted(self._scores.items(), key=lambda item: item[1], reverse=True)
        self._ordre= [joueur for joueur, _ in tries]
        return self._ordre

class Plateau:
    def __init__(self,ordre_joueurs: OrdreJoueurs |None=None):
        self._list_monuments=[]
        self._list_etablissements=[]
        self._catalogue = {}
        self._list_joueur=[]


    def list_joueurs(self):
        return self._list_joueur

    def ajouter_joueur(self,nom:str,IA:bool):
        for joueur in self._list_joueur:
            if joueur.nom == nom:
                raise ValueError("Ce nom est déjà utilisé.")
        self._list_joueur.append(Joueur(nom,IA))


    def ajouter_monument(self,monument):
        self._list_monuments.append(monument)

    def ajouter_etablissement(self,etablissement):
        self._list_etablissements.append(etablissement)
        self._catalogue[etablissement.nom]= [etablissement, etablissement.nombre_ex]

    def etablissement (self, nom : str):
        if nom not in self._catalogue.values() :
            raise ValueError(f"{nom} n'est pas dans le jeu ")
        else :
            return (self._catalogue[nom][0])

    def partie_terminee(self):
        for joueur in self._list_joueur:
            if joueur.gagnant():
                return True
        return False

    def demarrer_jeu(self,list_ordre):
        tour=list_ordre[0]
        indice=0
        while not self.partie_terminee():
            self.jouer_action(tour)
            if indice==len(list_ordre)-1:
                indice=0
            else:
                indice=indice+1
            tour=list_ordre[indice]
        for joueur in list_ordre:
            if len(joueur.list_monuments_acquis)==4:
                print(f"C'est {joueur.nom} qui a gagné la partie !")


    def etablissements_effet(self,joueur,lancer_de):
        list_effets=[]
        for etablissement in joueur.list_etablissements_acquis:
            if etablissement[0].valeur==lancer_de:
                list_effets.append(etablissement)
        return(list_effets)

    def etablissements_achetables(self, joueur) -> list:
        """Retourne les établissements que le joueur peut payer."""
        return [carte for carte in self._list_etablissements if (carte.cout <= joueur.argent and carte.nombre_ex!=0)]


    def monuments_achetables(self, joueur) -> list:
        """Retourne les monuments que le joueur peut payer."""
        return [carte for carte in self._list_monuments if (carte.cout <= joueur.argent and carte not in joueur.list_monuments_acquis)]


    def jouer_action(self,tour):
        print("\n" + "=" * 40)
        print("Au tour de ", tour.nom)
        print("." * 40)
        nombre_des=1
        for monument in tour.list_monuments_acquis:
            if monument.nom=="Gare":
                nombre_des= -16
                while not ( nombre_des == 1 or nombre_des == 2):
                    reponse = input("Combien de dés veux-tu lancer ? (1 or 2)")
                    if reponse.isdigit(): 
                        nombre_des = int(reponse)
                    if not (nombre_des == 1 or nombre_des == 2):
                        print("Ce n'est pas une réponse proposé, essayez encore")
                    
        [lancer_valeur,double]=les_des.lancer(nombre_des, tour)
        print(f"Ton lancer de dés a fait {lancer_valeur}")

        relancer="N"
        for monument in tour.list_monuments_acquis:
            if monument.nom=="Tour radio":
                relancer=input("Voulez-vous relancer les dés ? (Y or N)")
        if relancer=="Y":
            [lancer_valeur,double]=les_des.lancer(nombre_des, tour)
            print(f"Ton lancer de dés a fait {lancer_valeur}")
        print("-" * 40)
        self.jouer_etablissement(tour,lancer_valeur,double)
        
    def jouer_etablissement(self,tour,lancer_valeur,double):
        for joueur in self._list_joueur:
            if joueur!=tour:
                for etablissement , qte in list(joueur.list_etablissements_acquis.values()):
                    for i in range(qte) :
                        etablissement.activer(joueur, tour, self, lancer_valeur) ### bizarre de mettre plateau et la valeur des dés

        for etablissement , qte in list(tour.list_etablissements_acquis.values()):
            for i in range(qte): 
                etablissement.activer(tour, tour, self, lancer_valeur)
        
        print("-" * 40)
        print(f"Vous avez {tour.argent} pièces.")
        print()
        self.affichage_cartes(tour, double)
    
    def affichage_cartes(self,tour,double):
        print("Vos établissements")
        for etab , qte in tour.list_etablissements_acquis.values():
            E = etab.nom
            print(f"Exemplaire :{qte}  Nom: {E}")
        print()
        if len(tour.list_monuments_acquis) == 0 :
            print("Vous ne possédez pas de monument")
        else :
            print("Vos monuments")
            for j in range(len(tour.list_monuments_acquis)):
                print(f"{tour.list_monuments_acquis[j].nom}")
        print()
        self.achat_etablissment(tour, double)
            
    def achat_etablissment(self,tour,double):
        etablissements_achetables=self.etablissements_achetables(tour) ### créer la fonction qui renvoie les établissement pouvant être achetés
        nombre_etablissements_achetables=len(etablissements_achetables)
        if nombre_etablissements_achetables==0:
            print("Vous ne pouvez acheter aucun établissement.")
        else:
            print("Voici les établissements que vous pouvez acheter :")
            print("   Numéro 0 : Ne rien faire")
            for i in range (nombre_etablissements_achetables ):
                print(f"   Numéro {i+1}: {etablissements_achetables[i].nom} pour {etablissements_achetables[i].cout} pièces il en reste {etablissements_achetables[i].nombre_ex}")
            print(f"   Numéro {nombre_etablissements_achetables + 1} : Acheter un monument")
            numero_etablissement= -32
            while not (0 <= numero_etablissement <= (nombre_etablissements_achetables+1)):
                reponse = input("Que souhaitez vous faire ? Dites son numéro.") ### vérifier qu'il fait partie de la liste et plutôt demander un chiffre lié à l'établissement'
                if reponse.isdigit():
                    numero_etablissement = int(reponse)
                if not (0 <= numero_etablissement <= (nombre_etablissements_achetables +1 )):
                    print("Ce n'est pas une réponse proposé, essayez encore")
            
            if numero_etablissement == (nombre_etablissements_achetables+1 ):
                achat=False
                
            elif numero_etablissement == 0:
                achat = True
            
            else:
                tour.acheter(etablissements_achetables[numero_etablissement-1],self)
                print(f"Vous avez acheté {etablissements_achetables[numero_etablissement-1].nom}")
                print(f"Il vous reste {tour.argent} pièces.")
                achat = True
            print()
            self.achat_monument(tour,achat,double)
            
            
    def achat_monument(self,tour,achat,double):
        if achat==False:
            monuments_achetables=self.monuments_achetables(tour) ### créer la fonction qui renvoie les monuments pouvant être achetés
            nombre_monuments_achetables=len(monuments_achetables)
            if nombre_monuments_achetables==0:
                print("Vous ne pouvez acheter aucun monument.")
                print()
                self.achat_etablissment(tour,double)
            else:
                print("Voici les monuments que vous pouvez acheter :")
                print("   Numero 0 : Revenir à l'achat d'établissement")
                for i in range (nombre_monuments_achetables):
                    print(f"   Numéro {i+1}: {monuments_achetables[i].nom} pour {monuments_achetables[i].cout} pièces")
            numero_monument= -64
            while not (0<= numero_monument <= nombre_monuments_achetables):
                       reponse_m = input("Quel monument voulez-vous acheter ? Dites son numéro.")
                       if reponse_m.isdigit():
                           numero_monument = int(reponse_m) ### vérifier qu'il fait partie de la liste
                       if not (0 <= numero_monument <= nombre_monuments_achetables ):
                           print("Ce n'est pas une réponse proposé, essayez encore")
            if numero_monument == 0 :
                print()
                self.achat_etablissment(tour,double)                
            tour.acheter_monuments(monuments_achetables[numero_monument-1])
            print(f"Vous avez acheté {monuments_achetables[numero_monument-1].nom}")
            print(f"Vous avez {tour.argent} pièces.")
        print("=" * 40)

        ### si le joueur possède le parc d'attractions et a fait un double, on remet son nom au début de la liste des tours
        for monument in tour.list_monuments_acquis:
            if monument.nom=="Parc d'attraction" and double==True:
                self.jouer_action(tour)





Jeu=Plateau()
Jeu.ajouter_joueur("Sacha",False)
Jeu.ajouter_joueur("Ramy",False)
Jeu.ajouter_joueur("Swen",False)
list_des_joueurs=OrdreJoueurs(Jeu.list_joueurs())
ordre=list_des_joueurs.determiner_ordre()
les_des=De()

champs_de_ble=Champs_de_ble()
ferme=Ferme()
boulangerie=Boulangerie()
cafe=Cafe()
superette=Superette()
foret=Foret()
fromagerie=Fromagerie()
fabrique_de_meubles=Fabrique_de_meubles()
mine=Mine()
restaurant=Restaurant()
verger=Verger()
marche_de_fruits_et_legumes=Marche_de_fruits_et_legumes()
centre_d_affaires=Centre_d_affaires()
stade=Stade()
chaine_de_Television=Chaine_de_Television()


Jeu.ajouter_etablissement(champs_de_ble)
Jeu.ajouter_etablissement(ferme)
Jeu.ajouter_etablissement(boulangerie)
Jeu.ajouter_etablissement(cafe)
Jeu.ajouter_etablissement(superette)
Jeu.ajouter_etablissement(foret)
Jeu.ajouter_etablissement(fromagerie)
Jeu.ajouter_etablissement(fabrique_de_meubles)
Jeu.ajouter_etablissement(mine)
Jeu.ajouter_etablissement(restaurant)
Jeu.ajouter_etablissement(verger)
Jeu.ajouter_etablissement(marche_de_fruits_et_legumes)
Jeu.ajouter_etablissement(centre_d_affaires)
Jeu.ajouter_etablissement(stade)
Jeu.ajouter_etablissement(chaine_de_Television)

gare=Gare()
centre_commercial=Centre_commercial()
parc_dattraction=Parc_dattraction()
tour_radio=Tour_radio()

Jeu.ajouter_monument(gare)
Jeu.ajouter_monument(centre_commercial)
Jeu.ajouter_monument(parc_dattraction)
Jeu.ajouter_monument(tour_radio)

for joueur in Jeu.list_joueurs():
    joueur.ajouter_etablissement(champs_de_ble)
    joueur.ajouter_etablissement(boulangerie)



Jeu.demarrer_jeu(ordre)
