# Cas d'application

PLMXML est un format ouvert défini par Siemens et que l'on peut utiliser comme format d'export dans les logiciels de CAO. 

![](2_cylinder_engine.jpg)

*Fig.1 – Visualisation du fichier PLMXML fourni – Moteur à deux cylindres (auteur : Siemens, tous droits réservés).*

Dans le principe, ce document doit permettre la gestion du produit tout au long de son cycle de vie. 
Dans la pratique cependant, beaucoup des métiers concernés n'ont ni les logiciels compatibles avec ce format ni les compétences en génie mécanique nécessaires pour interpréter un document conçu par et pour des ingénieurs. 

Votre but est de transformer ce document sous la forme – classique dans le domaine de la mécanique – d'une "BOM" ("Bill of materials", en français : "nomenclature").

Ex :

PIÈCE  | COMPOSITION
-------|------------
chaise | <ul><li>dossier</li><li>assise</li><li>pied</li><li>pied</li><li>pied</li><li>pied</li></ul>
dossier| – Pièce de base –
assise | – Pièce de base –
pied   | – Pièce de base –

Vous sont fournis (si vous lancez `git clone https://github.com/benel/TP-DocNum.git`) : 
- `xslt/cv2html.xsl` – l'exemple de XSLT vu en cours,
- `xml/engine.plmxml` – le fichier XML à convertir,
- `dtd/plmxml.dtd` – une DTD subsumant le fichier XML à convertir.