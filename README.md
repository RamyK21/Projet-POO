
##Projet POO

import numpy as np
import random
import time
from unittest.mock import patch
from colorama import Fore, Style, init , deinit
deinit()
init(autoreset=True)    # la couleur est remise à zéro à la fin de chaque print

class De:
    def __init__(self, seed=None):
        self._hasard= random.Random(seed)
        self._resultat = 0

    @property
    def resultat (self):
        return self._resultat

    def lancer(self, nombre_des, joueur : 'Joueur'):
        """Lance 1 ou 2 dés à 6 faces et renvoie [total, double] (double = True si les deux dés sont identiques)."""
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

    def tester(self):
        """Teste la classe De."""
        j = Joueur("Test", False, "rien")
        res1, double1 = self.lancer(1, j)
        assert 1 <= res1 <= 6, "Résultat d'1 dé hors limites"
        assert isinstance(double1, bool)

        res2, double2 = self.lancer(2, j)
        assert 2 <= res2 <= 12, "Résultat de 2 dés hors limites"
        assert isinstance(double2, bool)
        print("Test De réussi")
        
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

    def tester(self):
        """Teste la classe Monuments et ses sous-classes."""
        gare = Gare()
        cc = Centre_commercial()
        parc = Parc_dattraction()
        tour = Tour_radio()
        assert (gare.nom, gare.cout) == ("Gare", 4)
        assert (cc.nom, cc.cout) == ("Centre commercial", 10)
        assert (parc.nom, parc.cout) == ("Parc d'attraction", 16)
        assert (tour.nom, tour.cout) == ("Tour radio", 22)
        print("Test Monuments réussi")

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

COULEURS = {"vert": Fore.GREEN + Style.BRIGHT, "bleu": Fore.BLUE + Style.BRIGHT,
            "rouge": Fore.RED + Style.BRIGHT, "violet": Fore.MAGENTA}

TROPHEE = "🏆"

def colorer_nom(nom, couleur):
    """Renvoie le nom écrit dans la couleur de la carte (vert, bleu, rouge ou violet)."""
    return COULEURS.get(couleur, "") + nom + Style.RESET_ALL

class Affichage:
    Delai = 0
    
    def pause(self):
        time.sleep(Affichage.Delai)
        
    def affirmation(self,affirmation,pause=True):
        print(affirmation)
        if pause:
            self.pause()
    
    def aff_compte(self,nom,argent):
        print(f"{nom} {Fore.YELLOW}argent{Style.RESET_ALL} : {argent}")
        print()
        self.pause()
        
    def aff_payerl(self,autre,argent,proprio,etab):
        print(f"{autre} paye {argent} à {proprio} à cause de l'établissement {etab}" )
        print()
        self.pause()
        
    def aff_gain(self,nom,etab,argent):
        print(f"L'établissement {etab} a rapporté à {nom} {argent} {Fore.YELLOW}pièces{Style.RESET_ALL}")
        print()
        self.pause()
    
    def question_Y_N(self,question):
        R = -1
        while not (R == "Y" or R == "N"):
            R = input(question)
            if not (R == "Y" or R == "N"):
                print("Ce n'est pas une réponse proposée, essayez encore")
        print()
        return(R)
    
    def question_choix(self,question,a,b):
        R=-2
        while not (a<= R <=b):
            reponse = input(question)
            if reponse.isdigit():
                R = int(reponse)
            if not (a<= R <=b):
                print("Ce n'est pas une réponse proposée, essayez encore")
        print()
        return(R)
    
    def aff_echange(self, proprietaire, proprio_etab, autre, autre_etab):
        print(f"{proprietaire} échange {proprio_etab} contre {autre_etab} de {autre}")
        print()
        self.pause()
    
    def aff_choix(self,num, choix):
        print(f"   Numéro {num} : {choix}")
        
    def aff_espace(self,symbole):
        print('\n' + symbole * 40)
    
    def choix_etab(self,n,nom_etab,cout,nombre_ex,couleur,etab_valeur):
        print(f"   Numéro {n} : {colorer_nom(nom_etab, couleur)} pour {cout} {Fore.YELLOW}pièces{Style.RESET_ALL}, il en reste {nombre_ex} , valeur : {etab_valeur}")
            
    def choix_monuments(self,n,nom,cout):
        print(f"   Numéro {n} : {nom} pour {cout} {Fore.YELLOW}pièces{Style.RESET_ALL}")
        
    def demander_nom (self,question):
        nom = input(question)
        return(f"{nom}")
    
    def choix_ia(self):
        print("   Numéro 1 : Facile")
        print("   Numéro 2 : Normal")
        d = self.question_choix("Quelle difficulté voulez-vous pour le bot ? Dites son numéro.", 1, 2)
        if d == 1 :
            d = "Facile"
        elif d == 2:
            d = "Normal"
        return d
    
    def aff_argent(self,nom,argent):
        print(f"{nom} possède {argent} {Fore.YELLOW}pièces{Style.RESET_ALL}")
        
    def aff_easter_egg(self):
        dessin = [
           r"       ___________      ",
           r"      '._==_==_=_.'     ",
           r"      .-\:      /-.    ",
           r"     | (|:.     |) |    ",
           r"      '-|:.     |-'     ",
           r"        \::.    /       ",
           r"         '::. .'        ",
           r"           ) (          ",
           r"         _.' '._        ",
           r"        '-------'       ",
        ]
        print()
        for ligne in dessin:
            print(Fore.YELLOW + Style.BRIGHT + ligne)
        print("BRAVO VOUS AVEZ TOUVER L'EASTER EGG")
        print()
        print("Vous gagnez une pièce et la Gare ")
        print("BONNE CHANCE")
        time.sleep(3)
        print()
        print()
        print()
        
    def tester(self):
        """Teste la classe Affichage avec des entrées simulées."""
        ancien_delai = Affichage.Delai
        Affichage.Delai = 0
        try:
            with patch("builtins.input", side_effect=["X", "Y"]):
                assert self.question_Y_N("Continuer ? ") == "Y"
            with patch("builtins.input", side_effect=["abc", "9", "2"]):
                assert self.question_choix("Choix ? ", 1, 3) == 2
            with patch("builtins.input", return_value="1"):
                assert self.choix_ia() == "Facile"
            print("Test Affichage réussi")
        finally:
            Affichage.Delai = ancien_delai

        
class Joueur:
    def __init__(self,nom:str,IA:bool,difficulte : str):
        self._nom:str=nom
        self._argent:int=3
        self._list_monuments_acquis:list=[]
        self._list_etablissements_acquis:list={} 
        self._IA:bool=IA
        self._difficulte = difficulte


    @property
    def nom(self):
        return(self._nom)


    @property
    def argent(self):
        return(self._argent)
    
    @property 
    def IA(self):
        return(self._IA)
    
    @property 
    def difficulte(self):
        return(self._difficulte)

    def gagnant(self): 
        """Renvoie True si le joueur a gagné la partie, c'est-à-dire s'il possède les 4 monuments, False sinon."""
        return len(self._list_monuments_acquis)==4

    @property
    def list_monuments_acquis(self):
        return self._list_monuments_acquis

    @property
    def list_etablissements_acquis(self):
        return self._list_etablissements_acquis

    def possede_monument(self, nom : str):
        """Renvoie True si le joueur possède le monument qui porte ce nom, False sinon."""
        for m in self.list_monuments_acquis :
            if m.nom == nom :
                return True
        return False

    def possede_monuments(self, monuments :Monuments ):
        """Renvoie True si le joueur possède le monument en question, False sinon."""
        for m in self.list_monuments_acquis :
            if m == monuments :
                return True
        return False
    
    def ajouter_etablissement (self , etab : 'Etablissement'):
        """Ajoute un établissement à la liste des établissements du joueur."""
        if etab.nom in self._list_etablissements_acquis :
            self._list_etablissements_acquis[etab.nom][1]+=1
        else :
            self._list_etablissements_acquis[etab.nom] = [etab, 1]

    def retire_etablissement (self, nom :str ):
        """Retire un établissement de la liste des établissements du joueur. (C'est utile pour le Centre d'affaires)"""
        etab , qte = self.list_etablissements_acquis[nom]
        if qte == 1 :
            del self._list_etablissements_acquis[nom]
        else :
            self._list_etablissements_acquis[nom][1] -= 1
   
    def compte_categ (self , categorie : str):
        """Donne le nombre d'établissements d'une certaine catégorie dans la liste des établissements du joueur. 
        (utile pour la Fromagerie et la Fabrique de meubles)"""
        n = 0
        for etab , qte in self.list_etablissements_acquis.values() :
            if etab.categorie == categorie :
                n += qte
        return n

    def etablissement_echangeable (self):
        """Renvoie la liste des établissements échangeables, donc tous les établissements sauf les violets."""
        etab_dispo = []
        for etab , qte in self._list_etablissements_acquis.values() :
            if etab.couleur != "violet" :
                etab_dispo.append(etab)
        return (etab_dispo)

    def acheter (self, etab : 'Etablissement' , plateau : 'Plateau'):
        """Achète un établissement puis l'ajoute à la liste des établissements du joueur."""
        self.payer(etab._cout)
        etab.nbr_ex(etab.nombre_ex-1)
        self.ajouter_etablissement(etab)

    def acheter_monuments(self, monuments: Monuments):
        """Achète un monument puis l'ajoute à la liste des monuments du joueur."""      
        if self.possede_monuments(monuments) :
            print(f"Vous possédez déjà {monuments.nom}")
            return
        if self._argent < monuments._cout :
            print("Vous n'avez pas assez d'argent")
        else :
            self.payer(monuments.cout)
            self.list_monuments_acquis.append(monuments)

    def paie (self,montant : int):
        self._argent += montant

    def payer (self, montant : int) :
        if self._argent < montant :
            print("Pas assez d'argent")
        else :
            self._argent -= montant

    def payer_limite(self, montant : int) :
        pay_max = min(self._argent, montant)
        self._argent-= pay_max
        return pay_max

    def tester(self):
        """Teste la classe Joueur."""
        j = Joueur("Ramy", False, "rien")
        assert j.argent == 3
        j.paie(7)
        assert j.argent == 10
        j.payer(2)
        assert j.argent == 8
        assert j.payer_limite(20) == 8
        assert j.argent == 0

        ble = Champs_de_ble()
        stade = Stade()
        j.ajouter_etablissement(ble)
        j.ajouter_etablissement(stade)
        assert j.compte_categ("champs") == 1
        assert j.etablissement_echangeable() == [ble]
        j.retire_etablissement("Champs de blé")
        assert "Champs de blé" not in j.list_etablissements_acquis

        j.paie(100)
        for m in [Gare(), Centre_commercial(), Parc_dattraction(), Tour_radio()]:
            j.acheter_monuments(m)
        assert j.gagnant() is True
        print("Test Joueur réussi")
        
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
    def nom_couleur(self):
        """Le nom de l'établissement, écrit dans sa couleur (pour l'affichage)."""
        return colorer_nom(self._nom, self._couleur)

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
        if self._categorie in ("magasin", "cafe") and proprietaire.possede_monument("Centre commercial"):
            montant +=1
        return montant


    def activer(self, proprietaire: Joueur, joueur_actif: Joueur, plateau: "Plateau", resultat_de: int):
        """Active l'effet d'un établissement, en fonction de sa couleur, de son propriétaire et du joueur en cours."""
        if self._couleur == "vert" and proprietaire is joueur_actif:
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de:
                    montant = self.gain(proprietaire)
                    joueur_actif.paie(montant)
                    Affichage().aff_gain(joueur_actif.nom, self.nom_couleur, montant)
                    
        if self._couleur == "bleu"  :
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de:
                    montant = self.gain(proprietaire)
                    proprietaire._argent += montant
                    Affichage().aff_gain(proprietaire.nom, self.nom_couleur, montant)

        if self._couleur == "rouge" and proprietaire is not joueur_actif:
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de :
                    montant = joueur_actif.payer_limite(self.gain(proprietaire))
                    proprietaire._argent += montant
                    Affichage().aff_payerl(joueur_actif.nom, montant, proprietaire.nom, self.nom_couleur)
                    Affichage().aff_gain(proprietaire.nom, self.nom_couleur, montant)

        elif self._couleur == "violet" and proprietaire is joueur_actif :
            for i in range (len(self.valeur)):
                if self._valeur[i] == resultat_de :
                     if proprietaire.IA:
                         self.activer_violet_bot(proprietaire,plateau)
                     else:
                         self.activer_violet(proprietaire,plateau)

    def tester(self):
        """Teste Etablissement et plusieurs sous-classes."""
        ancien_delai = Affichage.Delai
        Affichage.Delai = 0.0
        try:
            j1 = Joueur("Ramy", False, "rien")
            j2 = Joueur("Sacha", False, "rien")
            plateau = Plateau()
            plateau._list_joueur = [j1, j2]

            ble = Champs_de_ble()
            ble.activer(j1, j2, plateau, 1)
            assert j1.argent == 4

            cafe = Cafe()
            cafe.activer(j1, j2, plateau, 3)
            assert j2.argent == 2
            assert j1.argent == 5

            j1.ajouter_etablissement(Ferme())
            fromagerie = Fromagerie()
            fromagerie.activer(j1, j1, plateau, 7)
            assert j1.argent == 8

            stade = Stade()
            stade.activer(j1, j1, plateau, 6)
            assert j1.argent == 10
            assert j2.argent == 0
            print("Test Etablissement réussi")
        finally:
            Affichage.Delai = ancien_delai

    def activer_violet(self, propriétaire : "Joueur",plateau: 'Plateau'):
        pass

    def activer_violet_bot(self, proprietaire : "Joueur",plateau: 'Plateau'):
        pass

class Champs_de_ble(Etablissement):
    def __init__(self):
        super().__init__("Champs de blé",1,[1],"bleu","champs",1,6)

class Ferme(Etablissement):
    def __init__(self):
        super().__init__("Ferme",1,[2],"bleu","ferme",1,6)

class Boulangerie(Etablissement):
    def __init__(self):
        super().__init__("Boulangerie",1,[2,3],"vert","magasin",1,6)

class Cafe(Etablissement):
    def __init__(self):
        super().__init__("Café",2,[3],"rouge","cafe",1,6)

class Superette(Etablissement):
    def __init__(self):
        super().__init__("Supérette",2,[4],"vert","magasin",3,6)

class Foret(Etablissement):
    def __init__(self):
        super().__init__("Forêt",3,[5],"bleu","nature",1,6)

class Fromagerie(Etablissement):
    def __init__(self):
        super().__init__("Fromagerie",5,[7],"vert","usine",3,6)
    
    def gain (self,  proprietaire: Joueur):
        exemplaire = proprietaire.compte_categ("ferme")     
        montant = exemplaire * self._rapport
        return montant

class Fabrique_de_meubles(Etablissement):
    def __init__(self):
        super().__init__("Fabrique de meubles",3,[8],"vert","usine",3,6)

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
        super().__init__("Marché de fruits et légumes",2,[11,12],"vert","marche",2,6)

    def gain (self,  proprietaire: Joueur):
        exemplaire = proprietaire.compte_categ("champs")     
        montant = exemplaire * self._rapport
        return montant

class Centre_d_affaires(Etablissement):
    def __init__(self):
        super().__init__("Centre d'affaires",8,[6],"violet","ville",0,4)

    def activer_violet(self, proprietaire: "Joueur", plateau: 'Plateau'):
        """Permet au joueur humain d'échanger un établissement non violet avec un autre joueur."""
        mes_etablissements = proprietaire.etablissement_echangeable()
        autre_l = [j for j in plateau.list_joueurs() if j is not proprietaire and len(j.etablissement_echangeable()) > 0]
        if len(mes_etablissements) == 0:
            Affichage().affirmation("Vous n'avez pas de cartes échangeables.")
            return
        elif len(autre_l) == 0:
            Affichage().affirmation("Il n'y a pas de cartes échangeables.")
            return
        Affichage().affirmation("Vos établissements", pause=False)
        for k in range(len(mes_etablissements)):
            Affichage().aff_choix(k + 1, mes_etablissements[k].nom_couleur)
        P = Affichage().question_Y_N("Voulez-vous échanger un établissement ? (Y or N)")
        if P == "N":
            return
        # Choix de sa carte, du joueur cible puis de la carte à récupérer
        R = Affichage().question_choix("Quel établissement voulez-vous échanger ? Dites son numéro.", 1, len(mes_etablissements))
        Affichage().affirmation("Quel joueur souhaitez-vous voler ?", pause=False)
        for k in range(len(autre_l)):
            noms = ", ".join(e.nom_couleur for e in autre_l[k].etablissement_echangeable())
            Affichage().aff_choix(k + 1, f"{autre_l[k].nom} {noms}")
        N = Affichage().question_choix("Dites son numéro.", 1, len(autre_l))
        J = autre_l[N - 1]
        for j in range(len(J.etablissement_echangeable())):
            Affichage().aff_choix(j + 1, J.etablissement_echangeable()[j].nom_couleur)
        E = Affichage().question_choix("Quel établissement voulez-vous prendre ? Dites son numéro.", 1, len(J.etablissement_echangeable()))
        mon_etablissement = mes_etablissements[R - 1]
        autre_joueur = autre_l[N - 1]
        autre_carte = autre_joueur.etablissement_echangeable()
        autre_etablissement = autre_carte[E - 1]
        # Effectue l'échange des deux établissements
        proprietaire.retire_etablissement(mon_etablissement.nom)
        autre_joueur.retire_etablissement(autre_etablissement.nom)
        proprietaire.ajouter_etablissement(autre_etablissement)
        autre_joueur.ajouter_etablissement(mon_etablissement)
        Affichage().aff_echange(proprietaire.nom, mon_etablissement.nom_couleur, autre_joueur.nom, autre_etablissement.nom_couleur)
                    
    def activer_violet_bot(self, proprietaire : "Joueur",plateau: 'Plateau'):
        mes_etablissements = proprietaire.etablissement_echangeable()
        autre_l = [j for j in plateau.list_joueurs() if j is not proprietaire and  len(j.etablissement_echangeable())>0]
        if len(mes_etablissements) == 0 :
            Affichage().affirmation("Vous n'avez pas de cartes échangeables.")
            return
        elif len(autre_l) == 0 :
            Affichage().affirmation("Il n'y a pas de cartes échangeables.")
            return
        R = random.randint(0, len(mes_etablissements)-1)
        x = random.randint(0, len(autre_l)-1)
        autre = autre_l[x]
        N = x
        autre_echangeable = autre.etablissement_echangeable()
        E = random.randint(0, len(autre_echangeable)-1)
        mon_etablissement = mes_etablissements[R]
        autre_joueur = autre_l[N]
        autre_carte = autre_joueur.etablissement_echangeable()
        autre_etablissement = autre_carte[E]
        proprietaire.retire_etablissement(mon_etablissement.nom)
        autre_joueur.retire_etablissement(autre_etablissement.nom)
        proprietaire.ajouter_etablissement(autre_etablissement)
        autre_joueur.ajouter_etablissement(mon_etablissement)
        Affichage().aff_echange(proprietaire.nom, mon_etablissement.nom_couleur, autre_joueur.nom, autre_etablissement.nom_couleur)

class Stade(Etablissement):
    def __init__(self):
        super().__init__("Stade",6,[6],"violet","ville",2,4)
    
    def activer_violet(self, proprietaire, plateau):
        for autre in plateau.list_joueurs(): 
            if autre is not proprietaire:
                montant = autre.payer_limite(self._rapport)
                proprietaire.paie(montant)
                Affichage().aff_payerl(autre.nom,montant,proprietaire.nom,self.nom_couleur)
                Affichage().aff_compte(autre.nom,autre.argent)
        Affichage().aff_compte(proprietaire.nom, proprietaire.argent)
   
    def activer_violet_bot(self, proprietaire, plateau):
        for autre in plateau.list_joueurs(): 
            if autre is not proprietaire:
                montant = autre.payer_limite(self._rapport)
                proprietaire.paie(montant)
                Affichage().aff_payerl(autre.nom,montant,proprietaire.nom,self.nom_couleur)
                Affichage().aff_compte(autre.nom,autre.argent)
        Affichage().aff_compte(proprietaire.nom, proprietaire.argent)

class Chaine_de_Television(Etablissement):
    def __init__(self):
        super().__init__("Chaîne de télévision",7,[6],"violet","ville",5,4)

    def activer_violet(self, proprietaire : "Joueur",plateau: 'Plateau'):
        autre_l = [j for j in plateau.list_joueurs() if j is not proprietaire]
        for k in range(len(autre_l)):
            Affichage().aff_choix(k+1, f"{autre_l[k].nom} argent : {autre_l[k].argent}")
        C = Affichage().question_choix("À quel joueur voulez-vous prendre de l'argent ? Dites son numéro.", 1, len(autre_l))
        autre = autre_l[C-1]
        montant = autre.payer_limite(self._rapport)
        proprietaire.paie(montant)
        Affichage().aff_payerl(autre.nom, montant, proprietaire.nom, self.nom_couleur)

    def activer_violet_bot(self, proprietaire, plateau):
        """Choisit la cible selon la difficulté du bot et lui prend jusqu'à 5 pièces."""
        autre_l = [j for j in plateau.list_joueurs() if j is not proprietaire]
        if proprietaire.difficulte == "Facile":
            # Cible le joueur le moins riche
            L = []
            for autre in autre_l:
                arg = autre.argent
                L.append(arg)
            ind = np.argmin(L)
            autre = autre_l[ind]
            montant = autre.payer_limite(self._rapport)
            proprietaire.paie(montant)
            Affichage().aff_payerl(autre.nom, montant, proprietaire.nom, self.nom_couleur)
        if proprietaire.difficulte == "Normal":
            # Cible le joueur le plus riche
            L = []
            for autre in autre_l:
                arg = autre.argent
                L.append(arg)
            ind = np.argmax(L)
            autre = autre_l[ind]
            montant = autre.payer_limite(self._rapport)
            proprietaire.paie(montant)
            Affichage().aff_payerl(autre.nom, montant, proprietaire.nom, self.nom_couleur)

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
        """Renvoie True si au moins deux joueurs ont le même score"""
        scores= list(self._scores.values())
        for score in scores:
            if scores.count(score)>1:
                return True
        return False

    def determiner_ordre(self)->list[str]:
        """Classe les joueurs par ordre décroissant ; tout le monde relance en cas d'égalité"""
        self.lancer_des()
        while self.a_des_egalites():
            Affichage().affirmation("Égalité ! Tout le monde relance")
            self.lancer_des()
        tries=sorted(self._scores.items(), key=lambda item: item[1], reverse=True)
        self._ordre= [joueur for joueur, _ in tries]
        return self._ordre

    def tester(self) -> bool:
        """Vérifie que l'ordre est valide (tous les joueurs présents et scores décroissants)."""
        ordre = self.determiner_ordre()
        assert len(ordre) == len(self._joueurs), "Nombre de joueurs incorrect dans l'ordre"
        assert set(ordre) == set(self._joueurs), "Les joueurs ne correspondent pas"
        assert len(set(ordre)) == len(ordre), "Des joueurs apparaissent en double"
        scores_ordonnes = [self._scores[j] for j in ordre]
        assert scores_ordonnes == sorted(scores_ordonnes, reverse=True), "L'ordre n'est pas décroissant"
        print("Test OrdreJoueurs réussi :", [j.nom for j in ordre], scores_ordonnes)
        return True
    
#ordrejoueur = OrdreJoueurs([Joueur("Alice", False, "rien"),Joueur("Bob", False, "Facile"),Joueur("Chloé", False, "rien")])
#ordrejoueur.tester()
    

class Plateau:
    def __init__(self):
        self._list_monuments=[]
        self._list_etablissements=[]
        self._catalogue = {}
        self._list_joueur=[]
        self._des = De()


    def list_joueurs(self):
        return self._list_joueur

    def ajouter_joueur(self):
        """Initialise la liste de tous les joueurs, IA ou vrais joueurs."""
        Affichage().aff_espace("=")
        n = Affichage().question_choix("Combien de joueurs dans la partie ? ", 1, 4)
        # Saisie des joueurs humains avec vérification de l'unicité des noms
        for i in range(n):
            nom = Affichage().demander_nom(f"Comment vous appelez-vous ? Joueur {i+1} : ")
            IA = False
            noms_pris = [joueur.nom for joueur in self._list_joueur]
            while nom in noms_pris:
                Affichage().affirmation("Le nom est déjà pris")
                nom = Affichage().demander_nom(f"Comment vous appelez-vous ? Joueur {i+1} : ")
            self._list_joueur.append(Joueur(nom, IA, "rien"))
        # Ajout d'IA si solo ou si souhaité en multijoueur (max 4 joueurs au total)
        if n == 1:
            n_ia = Affichage().question_choix("Combien d'IA voulez-vous affronter ?", 1, 3)
            for i in range(n_ia):
                difficulte = Affichage().choix_ia()
                IA = True
                nom_ia = f"IA_{i+1}_{difficulte}"
                self._list_joueur.append(Joueur(nom_ia, IA, difficulte))
        elif 1 < n < 4:
            C = Affichage().question_Y_N("Voulez-vous ajouter une IA ? (Y or N)")
            if C == "Y":
                n_ia = Affichage().question_choix("Combien d'IA voulez-vous affronter ?", 1, 4 - n)
                for i in range(n_ia):
                    difficulte = Affichage().choix_ia()
                    IA = True
                    nom_ia = f"IA_{i+1}_{difficulte}"
                    self._list_joueur.append(Joueur(nom_ia, IA, difficulte))
                    
    def ajouter_monument(self,monument):
        self._list_monuments.append(monument)

    def ajouter_etablissement(self,etablissement):
        self._list_etablissements.append(etablissement)
        self._catalogue[etablissement.nom]= [etablissement, etablissement.nombre_ex]

    def etablissement (self, nom : str):
        if nom not in self._catalogue :
            raise ValueError(f"{nom} n'est pas dans le jeu ")
        else :
            return (self._catalogue[nom][0])
        
    def ini_debut_partie(self):
        """Ajoute les établissements de base pour chaque joueur."""
        for joueur in self.list_joueurs():
            joueur.ajouter_etablissement(self.etablissement("Champs de blé"))
            joueur.ajouter_etablissement(self.etablissement("Boulangerie"))

    def partie_terminee(self):
        """Renvoie True si un joueur a gagné, False sinon."""
        for joueur in self._list_joueur:
            if joueur.gagnant():
                return True
        return False

    def demarrer_jeu(self):
        """Lance le jeu !"""
        self.ajouter_joueur()
        list_des_joueurs=OrdreJoueurs(self.list_joueurs())
        ordre=list_des_joueurs.determiner_ordre()
        self.ini_debut_partie()
        tour=ordre[0]
        indice=0
        while not self.partie_terminee():
            self.jouer_action(tour)
            if indice==len(ordre)-1:
                indice=0
            else:
                indice=indice+1
            tour=ordre[indice]
        for joueur in ordre:
            if len(joueur.list_monuments_acquis)==4:
                Affichage().affirmation(f"C'est {joueur.nom} qui a gagné la partie !")


    def etablissements_achetables(self, joueur) -> list:
        """Retourne les établissements que le joueur peut payer."""
        L = []
        for carte in self._list_etablissements:
            e=0
            if carte.cout <= joueur.argent and carte.nombre_ex!=0:
                for etab  in joueur.list_etablissements_acquis:
                    if carte.couleur == "violet" and carte.nom == etab:
                        e+=1
                if e == 0:
                    L.append(carte)
        return L

    def monuments_achetables(self, joueur) -> list:
        """Retourne les monuments que le joueur peut payer."""
        return [carte for carte in self._list_monuments if (carte.cout <= joueur.argent and carte not in joueur.list_monuments_acquis)]
    
    def easter_egg(self,tour):
        if tour.argent > 0:
            return
        for etab ,qte in tour.list_etablissements_acquis.values() :
            if etab.couleur != "vert" or min(etab.valeur) < 7 :
                return
        if tour.possede_monument("Gare"):
            return
        Affichage().aff_easter_egg()
        tour.paie(1)
        tour.list_monuments_acquis.append(Gare())
        tour._nom = f"{tour._nom} {TROPHEE}"
            


    def jouer_action(self, tour):
        """Gère le lancer de dés (avec effets Gare et Tour radio) puis l'activation des cartes."""
        Affichage().aff_espace("=")
        Affichage().affirmation(f"Au tour de : {tour.nom}")
        Affichage().aff_espace("-")
        nombre_des = 1
        # Vérifie si le joueur possède la Gare pour lancer 2 dés
        for monument in tour.list_monuments_acquis:
            if monument.nom == "Gare":
                choix = "N"
                if tour.IA == True:
                    if tour.difficulte == "Facile":
                        x = 0 if random.random() < 3 / 4 else 1
                        if x == 0:
                            choix = "Y"
                    if tour.difficulte == "Normal":
                        x = 0 if random.random() < 1 / 4 else 1
                        if x == 0:
                            choix = "Y"
                else:
                    choix = Affichage().question_Y_N("Voulez-vous lancer 2 dés ? (Y or N)")
                if choix == "Y":
                    nombre_des = 2

        [lancer_valeur, double] = self._des.lancer(nombre_des, tour)
        Affichage().affirmation(f"Vous lancez {nombre_des} dé{'s' if nombre_des > 1 else ''}")
        Affichage().affirmation(f"Votre lancer de dés a fait {lancer_valeur}")

        # Vérifie si le joueur possède la Tour radio pour relancer les dés
        relancer = "N"
        for monument in tour.list_monuments_acquis:
            if monument.nom == "Tour radio":
                if tour.IA:
                    relancer = "Y" if lancer_valeur <= 4 else "N"
                else:
                    relancer = Affichage().question_Y_N("Voulez-vous relancer les dés ? (Y or N)")
        if relancer == "Y":
            [lancer_valeur, double] = self._des.lancer(nombre_des, tour)
            Affichage().affirmation(f"Votre lancer de dés a fait {lancer_valeur}")
        Affichage().aff_espace("-")
        self.easter_egg(tour)
        self.jouer_etablissement(tour, lancer_valeur, double)

        
    def jouer_etablissement(self,tour,lancer_valeur,double):
        for joueur in self._list_joueur:
            if joueur!=tour:
                for etablissement , qte in list(joueur.list_etablissements_acquis.values()):
                    for i in range(qte) :
                        etablissement.activer(joueur, tour, self, lancer_valeur) 

        for etablissement , qte in list(tour.list_etablissements_acquis.values()):
            for i in range(qte): 
                etablissement.activer(tour, tour, self, lancer_valeur)
        
        Affichage().aff_espace("-")
        Affichage().aff_argent(tour.nom,tour.argent)
        print()
        self.affichage_cartes(tour, double)
    
    def affichage_cartes(self,tour,double):
        Affichage().affirmation("Vos établissements", pause=False)
        for etab , qte in tour.list_etablissements_acquis.values():
            Affichage().affirmation(f"   Exemplaires : {qte}   Nom : {etab.nom_couleur} , Valeur : {etab.valeur}", pause=False)
        print()
        if len(tour.list_monuments_acquis) == 0 :
            Affichage().affirmation("Vous ne possédez pas de monument", pause=False)
        else :
            Affichage().affirmation("Vos monuments", pause=False)
            for j in range(len(tour.list_monuments_acquis)):
                Affichage().affirmation(f"{tour.list_monuments_acquis[j].nom}", pause=False)
        print()
        if len(self.monuments_achetables(tour)) > 0 and tour.IA == True:
            self.achat_monument_ia(tour,double)        
            return
        elif tour.IA == True :
            self.achat_etablissment_ia(tour, double)
            return
        self.achat_etablissment(tour, double)
    
    def achat_etablissment_ia(self,tour,double):
        etab = self.etablissements_achetables(tour)
        if len(etab) == 0:
            for monument in tour.list_monuments_acquis:
                if monument.nom=="Parc d'attraction" and double==True and not tour.gagnant():
                    self.jouer_action(tour)
                    return
        else:
            if tour.difficulte == "Facile":
                tour.acheter(etab[len(etab)-1],self)
                Affichage().affirmation(f"Vous avez acheté {etab[len(etab)-1].nom_couleur}")
                Affichage().aff_argent(tour.nom,tour.argent)
                for monument in tour.list_monuments_acquis:
                    if monument.nom=="Parc d'attraction" and double==True and not tour.gagnant():
                        self.jouer_action(tour)
                        return
            elif tour.difficulte == "Normal":
                x = random.randint(0,len(etab)-1)
                tour.acheter(etab[x],self)
                Affichage().affirmation(f"Vous avez acheté {etab[x].nom_couleur}")
                Affichage().aff_argent(tour.nom,tour.argent)
                for monument in tour.list_monuments_acquis:
                    if monument.nom=="Parc d'attraction" and double==True and not tour.gagnant():
                        self.jouer_action(tour)
                        return
    
    def achat_monument_ia(self,tour,double):
        monu = self.monuments_achetables(tour)
        if tour.difficulte == "Facile":
            tour.acheter_monuments(monu[0])
            Affichage().affirmation(f"Vous avez acheté {monu[0].nom}")
            Affichage().aff_argent(tour.nom,tour.argent)
            for monument in tour.list_monuments_acquis:
                if monument.nom=="Parc d'attraction" and double==True and not tour.gagnant():
                    self.jouer_action(tour)
                    return
        elif tour.difficulte == "Normal":
            tour.acheter_monuments(monu[len(monu)-1])
            Affichage().affirmation(f"Vous avez acheté {monu[len(monu)-1].nom}")
            Affichage().aff_argent(tour.nom,tour.argent)
            for monument in tour.list_monuments_acquis:
                if monument.nom=="Parc d'attraction" and double==True and not tour.gagnant():
                    self.jouer_action(tour)
                    return
                
    def achat_etablissment(self, tour, double):
        """Gère le menu d'achat d'un établissement pour un joueur humain."""
        achat = True
        etablissements_achetables = self.etablissements_achetables(tour)
        nombre_etablissements_achetables = len(etablissements_achetables)
        monuments_dispo = len(self.monuments_achetables(tour)) > 0
        if nombre_etablissements_achetables == 0:
            Affichage().affirmation("Vous ne pouvez acheter aucun établissement.")
            print()
            # Rien à acheter côté établissements : on propose directement les monuments (s'il y en a)
            self.achat_monument(tour, False, double, False)
        else:
            Affichage().affirmation("Voici les établissements que vous pouvez acheter :", pause=False)
            Affichage().affirmation("   Numéro 0 : Ne rien faire", pause=False)
            for i in range(nombre_etablissements_achetables):
                Affichage().choix_etab(i + 1, etablissements_achetables[i].nom, etablissements_achetables[i].cout, etablissements_achetables[i].nombre_ex,etablissements_achetables[i].couleur,etablissements_achetables[i].valeur)
            numero_max = nombre_etablissements_achetables
            if monuments_dispo:
                numero_max = nombre_etablissements_achetables + 1
                Affichage().affirmation(f"   Numéro {numero_max} : Acheter un monument", pause=False)
            numero_etablissement = Affichage().question_choix("Que souhaitez-vous faire ? Dites son numéro.", 0, numero_max)

            if monuments_dispo and numero_etablissement == numero_max:
                achat = False
                print()
                self.achat_monument(tour, achat, double)

            elif numero_etablissement == 0:
                print()
                # Rejoue un tour si le joueur a fait un double et possède le Parc d'attraction
                for monument in tour.list_monuments_acquis:
                    if monument.nom == "Parc d'attraction" and double == True and not tour.gagnant():
                        self.jouer_action(tour)
                        return
            else:
                tour.acheter(etablissements_achetables[numero_etablissement - 1], self)
                Affichage().affirmation(f"Vous avez acheté {etablissements_achetables[numero_etablissement - 1].nom_couleur}")
                Affichage().aff_argent(tour.nom,tour.argent)
                print()
                self.achat_monument(tour, achat, double)

    def achat_monument(self, tour, achat, double, retour=True):
        """Gère l'achat d'un monument puis vérifie le tour bonus du Parc d'attraction."""
        if achat == False:
            monuments_achetables = self.monuments_achetables(tour)
            nombre_monuments_achetables = len(monuments_achetables)
            if nombre_monuments_achetables == 0:
                Affichage().affirmation("Vous ne pouvez acheter aucun monument.")
                print()
            else:
                Affichage().affirmation("Voici les monuments que vous pouvez acheter :", pause=False)
                if retour:
                    Affichage().affirmation("   Numéro 0 : Revenir à l'achat d'un établissement", pause=False)
                for i in range(nombre_monuments_achetables):
                    Affichage().choix_monuments(i + 1, monuments_achetables[i].nom, monuments_achetables[i].cout)
                minimum = 0 if retour else 1
                numero_monument = Affichage().question_choix("Quel monument voulez-vous acheter ? Dites son numéro.", minimum, nombre_monuments_achetables)
                if numero_monument == 0:
                    print()
                    self.achat_etablissment(tour, double)
                    return
                tour.acheter_monuments(monuments_achetables[numero_monument - 1])
                Affichage().affirmation(f"Vous avez acheté {monuments_achetables[numero_monument - 1].nom}")
                Affichage().aff_argent(tour.nom,tour.argent)
        Affichage().aff_espace("=")

        # Si le joueur possède le parc d'attractions et a fait un double, on le fait rejouer.
        for monument in tour.list_monuments_acquis:
            if monument.nom == "Parc d'attraction" and double == True and not tour.gagnant():
                self.jouer_action(tour)

    def tester(self):
        """Teste la classe Plateau."""
        p = Plateau()
        p.ajouter_etablissement(Champs_de_ble())
        p.ajouter_etablissement(Boulangerie())
        p.ajouter_etablissement(Stade())
        p.ajouter_monument(Gare())

        j = Joueur("Alice", False, "rien")
        p._list_joueur = [j]
        p.ini_debut_partie()
        assert "Champs de blé" in j.list_etablissements_acquis
        assert "Boulangerie" in j.list_etablissements_acquis

        achetables = [e.nom for e in p.etablissements_achetables(j)]
        assert "Champs de blé" in achetables
        assert "Stade" not in achetables
        assert p.monuments_achetables(j) == []
        j.paie(2)
        assert len(p.monuments_achetables(j)) == 1
        print("Test Plateau réussi")


Jeu=Plateau()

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



Jeu.demarrer_jeu()

if __name__ == "__main__":
    De().tester()
    Monuments("Test", 0).tester()
    Affichage().tester()
    Joueur("Test", False, "rien").tester()
    Etablissement("Test", 0, [], "bleu", "champs", 0, 1).tester()
    OrdreJoueurs([Joueur("J1", False, "rien"), Joueur("J2", False, "rien")]).tester()
    Plateau().tester()
