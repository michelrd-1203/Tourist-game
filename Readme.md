Voici un fichier Markdown que tu peux copier et donner à une IA. Le nom **Tantara** n'est pas encore confirmé, car tu n'as pas encore choisi entre les trois propositions. Je l'ai marqué comme « proposé ».

````markdown
# Projet : Jeu touristique mobile sur les richesses de Madagascar

## 1. Vision générale
Un jeu d'exploration narrative géolocalisé qui fait découvrir les richesses de Madagascar à travers de vrais lieux. Le joueur ne se contente pas de répondre à des quiz : il visite des sites, observe son environnement, écoute des récits locaux et complète un carnet de voyage.

## 2. Nom du jeu
- **Statut : à confirmer**
- **Proposition retenue par l'IA :** Tantara (« histoire » ou « récit » en malagasy)
- **Accroche proposée :** *Chaque lieu a sa tantara.*
- **Autres options envisagées :** Ravinala Quest, Lalana

## 3. Concept et scénario
- **Héroïne :** Miora, une jeune guide en formation.
- **Point de départ :** son mentor lui confie un carnet de voyage inachevé. Certaines pages contiennent des énigmes, des croquis ou des messages audio, mais les lieux ne sont pas indiqués.
- **Objectif du scénario :** Miora et le joueur suivent les pistes à travers Madagascar pour compléter le carnet.
- **Évolution du personnage :** au début, Miora pense qu'un bon guide doit tout savoir. Elle comprend peu à peu qu'il faut observer, écouter et respecter les lieux et les personnes.
- **Fin :** le mentor demande à Miora d'ajouter son propre chemin au carnet.

## 4. But du jeu
- **Court terme :** terminer un parcours dans une région (trouver les lieux, réussir les défis, résoudre l'énigme finale).
- **Long terme :** remplir un grand carnet de découverte avec des cartes et des tampons.
- **Thèmes du carnet :**
  - nature et biodiversité ;
  - histoire et architecture ;
  - artisanat et savoir-faire ;
  - cuisine ;
  - musique, récits et langues.
- **Récompense finale :** une carte complète composée d'histoires locales et de parcours découverts (pas de coffre au trésor).

## 5. Gameplay
- **Type :** exploration narrative géolocalisée, sans 3D ni réalité augmentée au départ.
- **Boucle de jeu :**
  1. Le joueur choisit une aventure (par exemple 20 ou 40 minutes).
  2. Il reçoit un indice : devinette, photo recadrée ou message audio.
  3. Il se rend sur le lieu ou cherche le détail à proximité.
  4. Il résout un défi : observation, audio, énigme, association d'images, mots en malagasy avec traduction.
  5. Il découvre une histoire locale.
  6. Il gagne une page, un tampon ou une carte, plus l'indice suivant.
- **Énigme de chapitre :** à la fin d'un parcours, le joueur assemble les indices pour résoudre une énigme plus importante.
- **Principes de design :**
  - pas de chronomètre ni de pression pour courir ;
  - système d'aide ou d'indice supplémentaire pour éviter les blocages ;
  - plaisir lié à la découverte, pas à la performance.
- **Aucun compte obligatoire** pour jouer.

## 6. Premier prototype (MVP)
- Une seule ville ou région (à choisir).
- Un parcours de 4 étapes.
- 3 types de défis.
- Une énigme finale.
- Récits vérifiés avec des personnes locales.
- Textes simples et audios courts.

## 7. Direction artistique
- **Concept visuel :** carnet de voyage vivant, chaleureux, inspiré des paysages malgaches sans tomber dans les clichés.
- **Palette proposée :**
  - Rouge latérite `#B5532E`
  - Vert forêt `#2F5D46`
  - Bleu océan `#2A6F87`
  - Ocre doré `#D9A441`
  - Crème papier `#F5EBDD`
  - Brun nuit `#2B2118`
- **Typographie :**
  - titres : serif expressive à l'effet artisanal ;
  - interface : sans-serif très lisible sur mobile ;
  - mots malgaches : police ou style distinct.
- **Logo (proposé) :** une feuille de ravinala stylisée dont la nervure devient un chemin sinueux terminé par une épingle de carte.
- **Personnage :** Miora, illustrée au trait et à l'aquarelle.
- **Interface :**
  - carnet ouvert comme écran principal ;
  - cartes à collectionner au style papier vintage ;
  - tampons pour valider les étapes ;
  - navigation en bas : Carte · Carnet · Mission · Profil.
- **Ambiance sonore :** sons de nature, musique inspirée du kabosy, sons de tampon et de papier pour les récompenses.

## 8. Technologie
- **Front-end :** React + TypeScript + Vite.
- **Format :** PWA (site installable sur l'écran d'accueil, compatible iOS et Android).
- **Application Android :** Capacitor pour générer l'APK à partir du même code.
- **Carte :** Leaflet avec OpenStreetMap, en respectant les conditions du fournisseur de tuiles.
- **Localisation :** géolocalisation du navigateur, ou extension Capacitor dans l'APK.
- **Backend (optionnel) :** Supabase, pour synchroniser la progression ou gérer les contenus.
- **Hors ligne :** cache du site, des textes et des audios, stockage local.
- **Hébergement :** Cloudflare Pages ou Netlify.
- **Contraintes à prévoir :** GPS imprécis, connexion inégale, cartes en ligne non disponibles sans données.

## 9. Contraintes et points de vigilance
- Éviter les stéréotypes sur Madagascar (exotisme, réduction aux animaux).
- Faire valider les récits, langues, motifs et sons traditionnels par des habitants ou artistes malgaches, avec leur accord et une rémunération.
- Ne pas suivre les joueurs en continu : la localisation n'est utilisée que pendant une mission.
- Missions sur des lieux accessibles au public.
- Vérifier que le nom choisi n'est pas déjà utilisé (marque, application).
- Distribution : PWA en priorité ; APK via le site (installation manuelle, mises à jour moins automatiques) ; Google Play possible ensuite (frais d'inscription unique d'environ 25 $).

## 10. Questions ouvertes
- Nom définitif du jeu : Tantara, Ravinala Quest ou Lalana ?
- Ville ou région du premier parcours ?
- Public cible : familles, adolescents, touristes étrangers, habitants ?
- Langue principale : français, malagasy, ou bilingue ?
- Budget et équipe disponibles ?
````

Quand tu auras choisi le nom et la première région, dis-le-moi et je mettrai à jour le fichier.
