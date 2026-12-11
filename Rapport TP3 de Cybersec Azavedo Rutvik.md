# Rapport TP3 de Cybersec Azavedo Rutvik

## Attaque 1: BD fuitée et mots de passe

1. Utiliser System Informer pour trouver ou se trouve le database de le consoleApp.
![found db](image-1-2.png)
2. Utiliser sqlite browser pour trouver le mot de passe et leur nas 
![oof](image-2-2.png)
3. utiliser crack station pour craquer les mot de passes.
![cracking it](image-3-2.png)

### Correctif implanté

Description du correctif et lien vers le(s) commit(s). - [8b8b89c4e0b345fe79084fa575e5cccf909110f2](https://github.com/Rutvik-Azavedo/CyberSec-TP3/commit/6000ffff98fe630cdde9422157aedf9fbfa30a6a)

Note: J'ai change les versions de visual studio parce que le visual studio 2022 ne fonctionnait pas, et j'ai downloade Bcrypt avant de changer les versions, alor je n'ai pas le screenshot ou j'ai installe le Bcrypt avec Nu get dans tools.

1. Installer Bcrypt avec Nu get tools.

2. changer comment le chiffrement est code
![alt text](image-4.png)

# Verfication
3. Creer un compte pour voir si sa fonctionne proprement.
![alt text](image-5.png)

4. Trouver ou le db est stocke.
![alt text](image-6.png)

5. Voir le mot de passe et le nas.
![alt text](image-7.png)

6. Crack with crack station.
![alt text](image-8.png)

## Attaque 2: BD fuitée et chiffrement

1. Trouver un baseline et mettre le NAS a 123456789
![heckien!](image-1.png)

2. trouver le translation de notre test NAS 
![basleine](image-2.png)

3. Traduire le NAS et trouver comment sa se traduire. 
![alt text](image-3.png)


### 123456789 = bdfhjlnpr

simple a comparer 1=b et etc.

### bbbbbbbbb = 111111111
### bdfhjlbdf = 123456123
### hjlhjlhlj = 456456465
### rpnrpnrpn = 987987987
### bdfbdfbdf = 123123123
### lllrrrlll = 666999666


### Correctif implanté

Description du correctif et lien vers le(s) commit(s).

Où est stockée la clé et pourquoi.

Preuve que l'attaque ne fonctionne plus avec étapes + capture d'écran

## Attaque 3: Injection SQL (version originale)

1. Étape 1 + capture d'écran
2. Étape 2 + capture d'écran
3. etc.

### Correctif implanté

Description du correctif et lien vers le(s) commit(s).

Preuve que l'attaque ne fonctionne plus avec étapes + capture d'écran
