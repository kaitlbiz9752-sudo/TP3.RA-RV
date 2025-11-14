## Travail réalisée par :



**AITLBIZ Kaoutar**


**ENS Marrakech**



--------------------




## Voici mon lien de drive qui comporte mon projet de Unity Architecture d'ordinnateur et la vidéo déscriptive de cette mini_application :


https://drive.google.com/drive/folders/1EBNpBTnWnSoo94sAsvtd25tV7iIy6r0O?usp=sharing


----------------




# Mini-application RA éducative – Voyage à l’intérieur de l’ordinateur

## 1. Description du projet

Ce projet est une mini-application de **Réalité Augmentée (RA)** réalisée avec **Unity** et **Vuforia**.

Lorsqu’on pointe la caméra (webcam ou smartphone) sur des cartes représentant des composants d’ordinateur :

- **CPU** (processeur)  
- **GPU** (carte graphique)  
- **RAM** (mémoire vive)  
- **SSD** (disque de stockage)

L’application affiche :

- un **objet 3D** au-dessus de chaque image (cube, sphère, etc.)  
- une **petite animation** (rotation, translation…)  
- un **texte explicatif**  
- un **bouton “More”** par image pour afficher une description plus détaillée.

Objectif : créer un outil pédagogique simple pour expliquer les composants d’un ordinateur.

---

## 2. Prérequis

- **Unity** 2021 LTS ou 2022 LTS (éviter Unity 6 / 2024 pour Vuforia)
- **Vuforia Engine** (via `.unitypackage`)
- Une connexion internet pour :
  - créer une **License Key Vuforia**
  - créer la base d’images (**Target Manager**)

---

## 3. Création du projet Unity

1. Ouvrir **Unity Hub**
2. Cliquer sur **New Project**
3. Choisir le template : **3D Core**
4. Nom du projet, par exemple :
   RA_Architecture_Ordinateur


<img width="461" height="1011" alt="image" src="https://github.com/user-attachments/assets/1f1499bc-429c-4877-af39-69fb7c795343" />



----------
 ## 4. Installation de Vuforia (via .unitypackage)

1. Aller sur :
https://developer.vuforia.com/downloads/sdk


<img width="1531" height="689" alt="image" src="https://github.com/user-attachments/assets/883c2931-be8e-4f83-91de-606483037b2b" />



2. Télécharger : Vuforia Engine for Unity
→ vous obtenez un fichier du type :


```text
add-vuforia-package-11-4-4.unitypackage
```


3. Dans Unity :

Menu Assets → Import Package → Custom Package…

4. Sélectionner add-vuforia-package-XXX.unitypackage

5. Cliquer sur Import (tout cocher)

6. Vérifier que Vuforia est bien installé :

7. Menu GameObject → Vuforia Engine existe

8. Vous pouvez créer une AR Camera et un Image Target


--------------
## 5. Création de la License Key Vuforia

1. Aller sur : https://developer.vuforia.com

2. Se connecter, puis aller dans :
Plan & Licenses → License Manager

3. Cliquer sur Generate Basic License

4. Copier la License Key (long texte).

<img width="1244" height="586" alt="image" src="https://github.com/user-attachments/assets/d5ea75b9-ad8a-4651-8c6a-96a0de8c16d1" />


---------------
## 6. Configuration de la scène RA dans Unity

6.1. Remplacer la caméra principale

1. Dans l’onglet Hierarchy :

2. Supprimer Main Camera

3. Ajouter la caméra Vuforia :

4. Menu GameObject → Vuforia Engine → AR Camera

6.2. Ajouter la License Key dans Unity

1. Sélectionner AR Camera

2. Dans l’Inspector, cliquer sur Open Vuforia Configuration

3. Dans App License Key, coller la clé copiée sur le site

4. La clé reste affichée → Vuforia est activé


-----------------
## 7. Création de la base d’images (Target Manager)
7.1. Préparation des images

1. Prévoir 4 images (format JPG recommandé), par exemple :

CPU.jpg

GPU.jpg

RAM.jpg

SSD.jpg

Chaque image représente un composant informatique.

7.2. Créer la base de données sur le site Vuforia

1. Aller sur :
https://developer.vuforia.com/target-manager

2. Cliquer sur Create Database

3. Nom de la base :


```text
ComputerPartsDB
```

4. Type : Device Database

5. Cliquer Create

7.3. Ajouter les 4 images comme cibles (targets)

1. Pour chaque image :

2. Cliquer sur la base ComputerPartsDB

3. Cliquer sur Add Target

4. Type : Single Image

5. File : choisir CPU.jpg, GPU.jpg, RAM.jpg, SSD.jpg

6. Width : mettre 1

7. Name : CPU, GPU, RAM, SSD

8. Cliquer Add

Répéter pour les 4 images.




<img width="1444" height="754" alt="image" src="https://github.com/user-attachments/assets/f43efa35-9bb3-4fbb-9139-cb9c3cacd97f" />




7.4. Télécharger la base pour Unity

1. Toujours dans ComputerPartsDB

2. Cliquer sur Download Database

3. Choisir Unity Editor

4. Télécharger le fichier :


```text
ComputerPartsDB.unitypackage
```


------------------
## 8. Importer la base d’images dans Unity

1. Dans Unity :

Assets → Import Package → Custom Package…

2. Sélectionner ComputerPartsDB.unitypackage

3. Cliquer sur Import

4. Vérifier :

La base ComputerPartsDB apparaît dans les options d’Image Target



---------------------
## 9. Configuration des ImageTargets dans la scène
9.1. Charger/activer la base dans Vuforia

1. Sélectionner AR Camera

2. Open Vuforia Configuration

3. Dans la section Databases :

4. Ajouter/charger ComputerPartsDB

Cocher  Load et  Activate

9.2. Créer les 4 ImageTargets

1. Pour chaque composant :

Menu GameObject → Vuforia Engine → Image Target

Renommer l’objet dans la Hierarchy :


```text
CPU
GPU
RAM
SSD
```

2. Sélectionner l’ImageTarget (ex : CPU)
Dans l’Inspector :

Type : Predefined

Database : ComputerPartsDB

Image Target (ou Target Name) : CPU

3. Refaire pour :

GPU → Target : GPU

RAM → Target : RAM

SSD → Target : SSD


-----------------------
## 10. Ajout des objets 3D

1. Pour simplifier, on utilise des objets primitifs Unity.

Sur CPU → une Sphere

Sur GPU → un Cube

Sur RAM → un Cylinder

Sur SSD → une Capsule

Exemple pour CPU :

2. Sélectionner CPU dans la Hierarchy

Menu GameObject → 3D Object → Sphere

La Sphere devient enfant de CPU (sinon la glisser dessus)

3. Dans l’Inspector de la Sphere :


```text
Position : X = 0, Y = 0.05, Z = 0
Scale    : X = 0.1, Y = 0.1, Z = 0.1
```


4. Répéter pour les autres ImageTargets avec des objets différents.


-------------------------
## 11. Animation simple (rotation / translation)

11.1. Script de rotation (RotateObject)

1. Créer un script dans Assets :

Clic droit → Create → C# Script

Nom : RotateObject.cs

Code :


```text
using UnityEngine;

public class RotateObject : MonoBehaviour
{
    public Vector3 rotationSpeed = new Vector3(0f, 50f, 0f);

    void Update()
    {
        transform.Rotate(rotationSpeed * Time.deltaTime);
    }
}
```

2. Ajouter ce script sur un objet 3D (par ex. Sphere de CPU)

3. Régler rotationSpeed dans l’Inspector si besoin.

11.2. Script de translation (MoveUpDown)

1. Créer MoveUpDown.cs :


```text
using UnityEngine;

public class MoveUpDown : MonoBehaviour
{
    public float amplitude = 0.01f; // hauteur
    public float frequency = 1f;    // vitesse

    private Vector3 startPos;

    void Start()
    {
        startPos = transform.localPosition;
    }

    void Update()
    {
        float offset = Mathf.Sin(Time.time * frequency) * amplitude;
        transform.localPosition = startPos + Vector3.up * offset;
    }
}
```

2. Ajouter ce script sur un autre objet (ex. Cube de GPU).




------------------------


## 12. Texte explicatif au-dessus de chaque image (World Space)

12.1. Créer un Canvas enfant de l’ImageTarget

Exemple pour RAM :

1. Sélectionner RAM dans la Hierarchy

2. Menu GameObject → UI → Canvas




3. Dans l’Inspector du Canvas :

4. Render Mode : World Space

5. Ajuster le RectTransform :


```text
Position : X = 0, Y = 0.15, Z = 0
Scale    : X = 0.005, Y = 0.005, Z = 0.005
```


12.2. Ajouter un texte court (TextMeshPro)

1. Sélectionner Canvas_RAM

2. Menu GameObject → UI → Text - TextMeshPro




3. Entrer un texte :


```text
This is the RAM.
It stores temporary data used by the CPU.
```


4. Aligner au centre, ajuster la taille (Font Size).

5. Répéter la même logique pour CPU, GPU, SSD avec leurs Canvas et Text.


------------------------


## 13. Ajout d’un bouton “More” par image (texte détaillé)
13.1. Créer un texte long caché (MoreText)

Exemple pour RAM :

1. Sélectionner Canvas_RAM

2. Clic droit → UI → Text - TextMeshPro




3. Saisir un texte plus détaillé :


```text
The RAM stores temporary data used by the CPU while programs are running.
More RAM allows smoother multitasking and faster application loading.
```


4. Dans l’Inspector, décocher la case (en haut à gauche de l’objet) pour que MoreText_RAM soit désactivé au démarrage.

13.2. Ajouter un bouton “More” pour RAM

1. Toujours sous Canvas_RAM :

2. GameObject → UI → Button - TextMeshPro




3. Modifier le texte du bouton (enfant Text TMP) :

```text
More
```

4. Positionner le bouton sous le texte dans la Scene.

13.3. Script ToggleText pour afficher/masquer le texte

1. Créer ToggleText.cs :


```text
using UnityEngine;

public class ToggleText : MonoBehaviour
{
    public GameObject targetText;

    public void Toggle()
    {
        if (targetText != null)
        {
            targetText.SetActive(!targetText.activeSelf);
        }
    }
}
```

2. Ajouter ce script sur Button_RAM

3. Dans le champ Target Text (Inspector), glisser MoreText_RAM.

13.4. Connecter le bouton à la fonction Toggle()

1. Sur Button_RAM, dans le composant Button (Script) :

2. Dans On Click () :

3. Cliquer sur le +

4. Glisser Button_RAM dans l’objet

5. Choisir la fonction :

6. ToggleText → Toggle()


Résultat :

 - Lorsque l’image RAM est détectée, le bouton “More” apparaît.
 - En cliquant dessus, le texte MoreText_RAM s’affiche / disparaît.

7. Répéter ce schéma pour CPU, GPU, SSD (Canvas_CPU, Canvas_GPU, Canvas_SSD, etc.).

-------------------------------

## 14. Exemples de textes “More” par composant

- CPU

```text  
The CPU (Central Processing Unit) is the brain of the computer.
It reads instructions, performs calculations, and manages all system operations.
A faster CPU can execute tasks more efficiently, making programs run smoother and improving overall performance.
```


- GPU

```text
The GPU (Graphics Processing Unit) is responsible for drawing images, animations, and videos on the screen.
It processes many calculations in parallel, which makes it essential for gaming, 3D rendering, and video editing.
A powerful GPU improves visual quality and boosts performance in graphic-intensive applications.
```



- RAM

```text
The RAM stores temporary data used by the CPU while programs are running.
More RAM allows smoother multitasking and faster application loading.
Without enough RAM, the system can slow down when many applications are open.
```


- SSD

```text
The SSD (Solid State Drive) stores all your files, programs, and system data permanently.
Unlike older hard drives, it has no moving parts, which makes it faster and more reliable.
An SSD helps the computer start up quickly and load applications in just a few seconds.
```


-------------------------

## 15. Test et build
15.1. Test dans l’éditeur

1. Cliquer sur Play dans Unity.

2. Pointer la webcam vers les images affichées dans l'écran du téléphone .

3. Vérifier que :

- chaque carte affiche l’objet 3D

- l’animation (rotation ou translation) fonctionne

- le texte court s’affiche correctement

- le bouton “More” affiche/masque le texte long



-------------------------------

## Conclusion

Ce projet de mini-application en Réalité Augmentée a permis d’explorer de manière pratique l’intégration de Unity et Vuforia pour créer un outil pédagogique interactif. En utilisant des images cibles représentant les principaux composants d’un ordinateur, nous avons pu afficher des objets 3D, ajouter des animations simples, intégrer du texte explicatif et mettre en place une interface utilisateur interactive grâce aux boutons “More”.

Cette application démontre le potentiel de la RA dans le domaine de l’éducation, en offrant une expérience d’apprentissage immersive et intuitive. Elle permet aux utilisateurs de visualiser et comprendre le rôle de composants matériels comme le CPU, le GPU, la RAM ou le SSD, de manière plus concrète et engageante.

Au-delà de l’aspect technique, ce projet a permis de développer des compétences essentielles telles que :

- la création d’une scène Unity en 3D,

- la configuration d’une base d’images via Vuforia,

- l’utilisation de scripts C# pour l’animation et l’interactivité,

- la conception d’une interface utilisateur simple et ergonomique.




La Réalité Augmentée offre de nombreuses possibilités, et ce projet représente une première étape vers des applications éducatives plus riches et plus immersives.
