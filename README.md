# 📦 Gestion de Stock — Modélisation Merise

Projet de modélisation du système de gestion des entrées en stock pour l’entreprise **GCIVIL**, réalisé selon la méthode **Merise**.

Ce dépôt contient :
- Le dictionnaire de données
- Les règles de gestion
- Le MCD (PowerAMC + image)
- Le MLD (PowerAMC + image)
- Le modèle relationnel
- Les captures d’écran de PowerAMC

---

📘 Dictionnaire de données — Gestion de Stock
| Nom symbolique | Description | Nature | Type | Contraintes | Appartient à |
|----------------|-------------|--------|------|-------------|---------------|
| CodeProd       | Code unique du produit | NC | AN (Texte) | Unique, obligatoire | PRODUIT |
| DesigProd      | Désignation du produit | NC | AN (Texte) | Obligatoire | PRODUIT |
| PrixUnit       | Prix unitaire du produit | NC | N (Décimale) | > 0, obligatoire | PRODUIT |
| NumF           | Identifiant du fournisseur | NC | N (Entier) | Unique, obligatoire | FOURNISSEUR |
| NomF           | Nom du fournisseur | NC | AN (Texte) | Obligatoire | FOURNISSEUR |
| AdresseF       | Adresse du fournisseur | NC | AN (Texte) | Obligatoire | FOURNISSEUR |
| PrixAchat      | Prix d’achat d’un produit chez un fournisseur | NC | N (Décimale) | > 0, obligatoire | FOURNIR (association) |


---

# ⚖️ 2. Règles de gestion

RG1 : Un fournisseur peut livrer 0 à N produits.
RG2 : Un produit peut être fourni par 0 à N fournisseurs.
RG3 : Pour chaque couple (Produit, Fournisseur), un PrixAchat est enregistré.
RG4 : PrixAchat doit être strictement supérieur à 0.
RG5 : PrixUnit doit être strictement supérieur à 0.
RG6 : CodeProd est unique dans PRODUIT.
RG7 : NumF est unique dans FOURNISSEUR.
RG8 : Le couple (CodeProd, NumF) est unique dans FOURNIR.

---

# 🧱 3. MCD — Modèle Conceptuel des Données

<img width="837" height="488" alt="mcd" src="https://github.com/user-attachments/assets/5979d235-a88a-4a65-b276-6382b7dd9a79" />

## 📌 Description textuelle

# Entités :
- PRODUIT(CodeProd, DesigProd, PrixUnit)
- FOURNISSEUR(NumF, NomF, AdresseF)

# Association :
- FOURNIR(NumF, CodeProd, PrixAchat)

# Cardinalités :
FOURNISSEUR (0,N) —— FOURNIR —— (0,N) PRODUIT

# Justification :
- Un fournisseur peut livrer plusieurs produits.
- Un produit peut avoir plusieurs fournisseurs.
- Le prix d’achat dépend du couple fournisseur–produit.

---

# 🛠 4. MLD — Modèle Logique des Données

<img width="808" height="470" alt="mld" src="https://github.com/user-attachments/assets/4f8ebe08-a429-4ac8-ba56-e84f57f6f406" />

## 📌 Description textuelle

PRODUIT(
CodeProd PK,
DesigProd,
PrixUnit
)

FOURNISSEUR(
NumF PK,
NomF,
AdresseF
)

FOURNIR(
NumF PK, FK → FOURNISSEUR.NumF,
CodeProd PK, FK → PRODUIT.CodeProd,
PrixAchat
)


---

# 🗄️ 5. Modèle relationnel

PRODUIT(
  CodeProd PRIMARY KEY,
  DesigProd,
  PrixUnit
)

FOURNISSEUR(
  NumF PRIMARY KEY,
  NomF,
  AdresseF
)

FOURNIR(
  CodeProd,
  NumF,
  PrixAchat,
  PRIMARY KEY (CodeProd, NumF),
  FOREIGN KEY (CodeProd) REFERENCES PRODUIT(CodeProd),
  FOREIGN KEY (NumF) REFERENCES FOURNISSEUR(NumF)
)



