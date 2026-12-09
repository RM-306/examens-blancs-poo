# Fiche de révision — Capteurs (UM4RBM12)

Contenu : formules à connaître, résumé des CM1 à CM3, TD2 corrigé, TD1 corrigé, pièges d'examen.

---

## 1. Les formules à connaître par cœur

| Formule | Usage |
|---|---|
| **d = v·t / 2** | Temps de vol : le /2 vient de l'aller-retour |
| **v = √(γ·R·T)** | Vitesse du son. Air : γ = 1,4 et R = 287 J·kg⁻¹·K⁻¹. **T en kelvins** (T(K) = T(°C) + 273,15) |
| **v = λ·f = λ/T** | Lien vitesse, longueur d'onde et fréquence d'une onde |
| **2D = λ·θ/(2π)**, avec λ = c/f | Laser par déphasage : θ est le déphasage, f la fréquence de modulation |
| **Z = f·L / d** | Stéréovision : L = ligne de base (écart entre les caméras), d = u₁ − u₂ la disparité en pixels, f la focale en pixels |
| **z = f·d / (p + f·tan θ)** | Triangulation optique 1D (proximètres IR) |
| **L_P = 10·log₁₀(P/P₀)** dB | Plage dynamique. Exemple : de 1 mW à 20 W, on obtient environ 43 dB |
| **Non-linéarité (%) = 100·D_max / X_m** | D_max : écart maximal à la droite idéale ; X_m : valeur pleine échelle de l'entrée |
| **Exactitude (%) = 100·(1 − \|x − v\|/v)** | x : valeur mesurée ; v : valeur réelle |
| **Précision = Y_m / σ** | Y_m : valeur pleine échelle de la sortie ; σ = √(Σ(xᵢ − x̄)²/(N − 1)) |

**Ordres de grandeur :**
- **Son :** 0,3 m/ms, donc un sonar met environ 10 ms pour 3 m.
- **Lumière :** 0,3 m/ns, donc un laser met environ 10 ns pour 3 m.

---

## 2. Résumé des 3 cours

### CM1 : introduction et classification

**Paradigme « See-Think-Act » :** perception, puis décision, puis action. Le paradoxe de Moravec dit que, pour un robot, les tâches faciles pour l'humain (percevoir, avoir du bon sens) sont difficiles, et inversement.

**Classification sur deux axes :**
- **Proprioceptif :** il mesure l'état interne du robot (codeur, gyroscope, tension de batterie).
- **Extéroceptif :** il mesure l'environnement (sonar, laser, caméra).
- **Passif :** il ne fait que recevoir un signal (caméra, thermomètre, micro).
- **Actif :** il émet de l'énergie et mesure ce qui revient (sonar, laser, radar, caméra RGB-D).

**Caractéristiques d'un capteur :**
- **Champ de vue.**
- **Portée** (*range*) : valeurs minimale et maximale mesurables.
- **Plage dynamique**, en dB.
- **Résolution** : la plus petite variation détectable.
- **Fréquence ou bande passante** : limitée par l'échantillonnage (Shannon).
- **Linéarité.**
- **Temps de réponse** : le temps pour entrer dans la bande de tolérance autour de la valeur finale.
- **Sensibilité** : la pente de la courbe de sortie.
- **Sensibilité croisée** : la réaction à d'autres influences (métal pour un compas, deux sonars face à face).
- **Exactitude ≠ précision :**
  - **exactitude** = proximité avec la valeur vraie (pas de biais) ;
  - **précision** = reproductibilité (faible dispersion σ). Pense au schéma des 4 cibles.

**Les erreurs :**
- **Systématiques** (déterministes) : elles se modélisent et se compensent, par exemple la distorsion d'une caméra par étalonnage.
- **Aléatoires** : elles se décrivent seulement de façon probabiliste (bruit, échos parasites).

### CM2 : capteurs proprioceptifs et premiers extéroceptifs

**Odométrie :** on intègre les tours de roue. C'est précis localement mais ça **dérive** sur de longs parcours (glissement, mesure imparfaite).

**Codeurs rotatifs :**
- **Absolu :** il donne directement la position, et ne la perd pas si l'alimentation est coupée. Il faut une piste et un couple émetteur/récepteur **par bit**. Le **code Gray** est préférable au binaire : un seul bit change à chaque pas, donc pas d'erreur de lecture pendant les transitions.
- **Incrémental :** il compte des impulsions de mouvement. En quadrature, deux voies **A et B déphasées de 90°** donnent le **sens de rotation**. Une voie **index I** donne une impulsion par tour, qui sert de référence.

**Gyroscopes :** ils dérivent tous et demandent un recalage.
- **Mécanique :** conservation du moment cinétique (couple = I·ω·Ω).
- **Optique :** effet **Sagnac**, très précis (environ 0,0001 °/s).
- **MEMS :** force de **Coriolis** sur des masses vibrantes. Ils sont petits, peu chers et sobres.

**Centrale inertielle (IMU) :** accéléromètre + gyroscope (parfois magnétomètre), soit 6 DDL. On intègre le gyroscope une fois pour l'orientation. Pour l'accéléromètre, on retire la gravité puis on intègre deux fois pour la position : c'est très sensible aux erreurs.

**Capteurs de contact :**
- **Bumper :** information tout ou rien. Peu cher, robuste, mais pauvre en information.
- **Capteur d'effort 6 DDL :** il mesure le torseur (3 forces + 3 couples). Il est cher, fragile, doit être étalonné et a une faible plage de mesure.

**Magnétomètre :** il mesure le champ terrestre (environ 47 µT en France), par effet Hall, fluxgate, etc. Il est perturbé par le métal.

**Balises et GPS :**
- **GPS :** 31 satellites à 20 180 km d'altitude, **au moins 4 satellites** nécessaires (3 coordonnées + l'horloge), mesure par temps de vol. Exactitude d'environ 5 m à l'horizontale, mise à jour de 1 à 4 Hz.
- **Variantes plus précises :** DGPS (environ 10 cm, grâce à une station fixe de position connue), RTK (centimétrique).
- **Ce qui dégrade le GPS :** signal bloqué par des bâtiments, intérieur ou tunnel, multi-trajets (réflexions), brouillage.
- **Autres balises :** rétroréfléchissantes, optiques actives (Lighthouse), ultrasons, radio UWB (environ 10 cm).

**Sonar :**
- d = v·t/2, avec v = √(γRT) qui **dépend de la température**.
- Fréquence de 40 à 180 kHz, **cône de 20° à 70°**, portée de 0,1 à 5 m.
- **Problèmes :** surfaces qui absorbent le son, **réflexion spéculaire** si la surface n'est pas perpendiculaire (fenêtres, angles), échos multiples, et mauvaise résolution angulaire à cause du cône.

### CM3 : capteurs extéroceptifs avancés

**LIDAR :** longueur d'onde de 780 à 900 nm (infrarouge proche), miroir rotatif. Deux méthodes :
1. **Laser pulsé** (SICK) : mesure directe du temps de vol. Il faut une électronique à la picoseconde.
2. **Déphasage** (Hokuyo) : onde modulée, 2D = λθ/(2π). C'est plus simple à réaliser. La confiance est faible sur les objets sombres ou lointains (signal reçu faible).

**Lidars commerciaux :** RPLIDAR (6 m, 1°, 400 €), URG-04LX (5,6 m, 0,352°, 3500 €), Velodyne 3D (64 canaux, 120 m, 75 k$). Les lidars **mécaniques** tournent ; les **solid-state** (MEMS, Flash) sont plus robustes mais ont un champ de vue étroit et sont sensibles au brouillard.

**Caméras :** objectif + capteur (CCD ou CMOS), **matrice de Bayer** pour la couleur.
- **Monoculaire :** pas de profondeur directe. On la retrouve par Structure-from-Motion, Shape-from-Shading ou Shape-from-Focus.
- **Stéréo :** **Z = fL/d** après mise en correspondance des deux images.
- **Omnidirectionnelle :** multi-caméras (problème d'assemblage des images), catadioptrique (miroir), fisheye (distorsions).

**Caméra temps de vol** (Kinect v2) : elle projette de l'infrarouge modulé et donne une carte de profondeur. Elle peut être perturbée par d'autres sources d'infrarouge.

**Triangulation :**
- **1D :** proximètres IR, 5 à 20 cm, « bumper immatériel ».
- **Lumière structurée :** Kinect v1. Vision **active** : marche dans le noir, pas besoin de texture.

**Caméra événementielle :** chaque pixel envoie un événement **asynchrone** dès que |Δ log I| ≥ C (C = seuil). Latence de l'ordre de la microseconde, plage dynamique supérieure à 120 dB, faible consommation.

**Tableau récapitulatif du cours, à connaître :**
- **Proprioceptifs :** codeurs, potentiomètres, gyroscopes, inclinomètres.
- **Extéroceptifs actifs :** sonar, laser, triangulation, lumière structurée, GPS, balises, radar Doppler.
- **Extéroceptifs passifs :** caméra, compas.
- **Codeur optique :** proprioceptif **actif**, car il contient sa propre LED. Le potentiomètre est proprioceptif **passif**.

---

## 3. TD2 corrigé

### Exercice I : télémètre par temps de vol
Cahier des charges : de 10 cm à 10 m, précision Δd = 5 mm, durée de mesure τ = 10 ms, air à 25 °C.

**a)** t = 2d / v

**b)** Vitesse du son à 25 °C : v = √(1,4 × 287 × 298,15) ≈ **346 m/s**.

| Onde | t_min (d = 0,1 m) | t_max (d = 10 m) |
|---|---|---|
| Lumière (3·10⁸ m/s) | 2 × 0,1 / 3·10⁸ = **0,67 ns** | **66,7 ns** |
| Son (346 m/s) | 0,2 / 346 = **0,58 ms** | 20 / 346 = **57,8 ms** |

**c)** Δt = 2·Δd / v
- **Lumière :** Δt = 0,01 / 3·10⁸ = **33 ps**. Il faudrait une horloge de 30 GHz, alors qu'on n'a que quelques centaines de MHz : c'est **impossible par comptage direct**. On utilise alors la **mesure de déphasage**.
- **Son :** Δt = 0,01 / 346 = **29 µs**, soit une horloge d'environ 35 kHz : c'est facile. Mais t_max = 57,8 ms dépasse τ = 10 ms, et 10 m est hors de portée d'un sonar : **le son ne respecte pas le cahier des charges**.

### Exercice II-A : codeur incrémental sur l'arbre moteur
Données : vitesse 0,1 m/s, pas de la vis 20 mm, course 1 m, réduction 0,5, précision 0,03 mm.

**a)** Vitesse de la vis : 0,1 / 0,020 = **5 tr/s**.

**b)** Vitesse du moteur : 5 / 0,5 = **10 tr/s**. Le moteur tourne deux fois plus vite que la vis.

**c)** Un tour de moteur fait avancer de 20 × 0,5 = 10 mm. Points par tour = 10 / 0,03 = 333,3, donc **334 points/tour** (on arrondit toujours au-dessus).

**d)** Fréquence maximale : 334 × 10 = **3 340 Hz**, soit environ 3,3 kHz.

**e)** Course : 1000 mm / 10 mm = 100 tours de moteur, soit 100 × 334 = **33 400 impulsions**.

**f)** 2¹⁵ = 32 768 < 33 400 ≤ 2¹⁶ = 65 536, donc **16 bits**.

**g)** Deux voies A et B en **quadrature** (déphasées de 90°). Au front montant de A, on lit B : si B = 0, c'est un sens ; si B = 1, c'est l'autre. Autrement dit, la voie qui est en avance donne le sens.

### Exercice II-B : codeur absolu multitours en bout de vis
Données : vitesse 0,05 m/s, pas 2 mm, course 40 cm, précision 0,01 mm.

**a)** 0,05 / 0,002 = **25 tr/s**.

**b)** 2 / 0,01 = 200 codes/tour. Le code étant binaire, on prend la puissance de 2 supérieure : **256 codes/tour**.

**c)** 400 mm / 2 mm = **200 tours**.

**d)** Position dans le tour : 256 = 2⁸, donc **8 entrées TOR** (tout ou rien).

**e)** Nombre de tours : 200 ≤ 256 = 2⁸, donc **8 entrées TOR**. Il faut **16 entrées au total**.

### Exercice III : sonar
Données : émission à 40 kHz, horloge f_c = 17,1 kHz, v = 343 m/s.

**a)** Période de l'horloge : T_c = 1 / 17 100 = 58,5 µs. Distance parcourue par l'onde pendant une impulsion : 343 × 58,5·10⁻⁶ = **0,020 m = 2 cm**. Comme c'est un aller-retour, une impulsion correspond à **1 cm** de distance à l'obstacle : l'afficheur lit donc directement la distance en cm.

**b)** Le plus grand nombre à 3 chiffres est **999**. Temps correspondant : t = 999 / 17 100 = **58,4 ms**, soit 19,98 m d'aller-retour et une distance maximale d'environ 10 m.

**c)** Pour d = 5 m : t = 2 × 5 / 343 = **29,2 ms**. L'afficheur indique environ 499, ce qui correspond à environ 5 m.

---

## 4. TD1 corrigé

### Exercice I-1 : classement des capteurs de l'AmigoBot
Les 5 capteurs sont **actifs et extéroceptifs** : ce sont des télémètres.

| | Sonars ×8 | SICK TiM510 | RPLIDAR A1 | Hokuyo URG-04LX | Hokuyo UTM-30LX-EW |
|---|---|---|---|---|---|
| Principe | temps de vol ultrason | temps de vol laser pulsé | **triangulation** laser | laser, déphasage | temps de vol laser, multi-écho |
| Portée | 0,1 à 5 m | 0,05 à 4 m | 0,2 à 6 m | 0,02 à 5,6 m | 0,1 à 30 m |
| Champ de vue | environ 360° (8 directions) | 270° | 360° | 240° | 270° |
| Résolution angulaire | cône (mauvaise) | 3° | 1° | 0,352° | 0,25° |
| Fréquence | 2,5 Hz par sonar | 15 Hz | 5,5 Hz | 10 Hz | 40 Hz |
| Précision | — | ±40 mm | < 1 % de d | ±10 mm | ±30 mm |
| Consommation | robot | 3 W | ≈ 1,2 W | ≤ 2,5 W | ≤ 8,4 W |
| Masse | — | 150 g | 170 g | 160 g | 210 g |

### Exercice I-2 : quel capteur pour quel cas
Le critère clé est l'**écart entre deux rayons à la distance r : Δs = r·Δθ** (Δθ en radians).

- **a) Pieds de table à 5 m dans le noir → UTM-30LX-EW** (l'URG-04LX est à la limite).
  - Le noir ne gêne pas : tous les capteurs sont actifs.
  - TiM510 exclu : sa portée s'arrête à 4 m.
  - Sonar exclu : son cône est trop large pour séparer les pieds.
  - RPLIDAR insuffisant : 8,7 cm entre deux rayons, donc un pied peut passer entre eux.
- **b) Vélo à 15 km/h, à 10 m → UTM-30LX-EW**, le seul dont la portée dépasse 10 m. À 40 Hz, le vélo avance de seulement 10 cm entre deux mesures.
- **c) Baie vitrée → les sonars.** Le verre laisse passer ou dévie le laser, alors qu'il réfléchit les ultrasons. Pour l'orientation : faire pivoter le robot et chercher la distance minimale, qui correspond à la normale à la vitre.
- **d) Carte 2D d'un gymnase de 30 × 40 m à 5 cm → UTM-30LX-EW** : sa portée de 30 m couvre le gymnase depuis le centre, et sa précision de ±3 cm est inférieure à 5 cm.

### Exercice II : robots mobiles
La méthode : pour chaque robot, donner la **locomotion**, puis pour chaque capteur son **type** (proprio/extéro, actif/passif), son **principe** et la **grandeur mesurée**. Ce tableau vient de connaissances générales, pas d'une fiche du cours : vérifier un point précis avant de le citer.

| Robot | Locomotion | Capteurs principaux |
|---|---|---|
| Khepera IV | roues différentielles, Ø 14 cm | proximètres IR, ultrasons, IMU, caméra, codeurs |
| E-Puck2 | roues différentielles, Ø 7 cm | proximètres IR, capteur de distance ToF, caméra, IMU, micros (moteurs pas-à-pas) |
| LoCoBot | base à roues + bras | caméra RGB-D RealSense, lidar, codeurs des servos, bumpers |
| Husky A300 | 4 roues skid-steer, extérieur | codeurs, IMU, GPS, lidar 3D, caméras |
| Spot | quadrupède | caméras stéréo à 360°, IMU, codeurs articulaires, lidar en option |
| Mavic 4 Pro | quadrirotor | GNSS, IMU, compas, baromètre, vision omnidirectionnelle |
| Crazyflie | nano-quadrirotor (27 g) | IMU, baromètre ; modules : flux optique + ToF, UWB, Lighthouse |
| Atlas | humanoïde | caméras, lidar, IMU, codeurs, capteurs d'effort |
| SeaExplorer | planeur sous-marin (ballast) | CTD (conductivité, température, profondeur), pression, compas, GPS en surface |
| Aquanaut | AUV/ROV transformable | DVL (loch Doppler), centrale inertielle, sonar, caméras, pression |

---

## 5. Pièges à éviter à l'examen
- **Oublier le /2** de l'aller-retour, ou au contraire le mettre deux fois.
- **Température en °C** dans √(γRT) : il faut des **kelvins**.
- **Arrondir le nombre de points d'un codeur vers le bas** : arrondis toujours vers le haut. Pour un codeur absolu, prends la **puissance de 2** supérieure.
- **Nombre de bits :** cherche le plus petit n tel que 2ⁿ ≥ N.
- **Rapport de réduction :** vérifie si le codeur est sur le moteur ou sur la vis.
- **Exactitude ≠ précision.**
- **Actif ≠ extéroceptif :** un codeur optique est actif mais proprioceptif.
- **Verre :** pense au sonar, pas au laser. **Noir :** les capteurs actifs fonctionnent quand même.
- **Laser par temps de vol direct :** il faut une résolution de l'ordre de la picoseconde, d'où la méthode par déphasage.

Pour s'entraîner : refaire le TD2 sur papier sans regarder, puis comparer avec les résultats ci-dessus.
