## Mettre à jour l'Overlay depuis le déploiement du nouveau node et de jklm.macadelic.wtf

# Cliquer sur le logo tampermonkey, puis sur Tableau de bord

![ici](https://github.com/macadelic80/jklm-overlay/blob/master/tuto1.png)

Puis cliquer sur JKLM Overlay

![ici](https://github.com/macadelic80/jklm-overlay/blob/master/tuto2.png)

et remplacer

```
// ==UserScript==
// @name         JKLM Overlay
// @namespace    http://tampermonkey.net/
// @version      0.1
// @description  Bombparty Overlay + JKLM autolinker
// @author       Macadelic
// @match        https://jklm.fun/*
// @match        https://phoenix.jklm.fun/games/bombparty/
// @grant        none
// ==/UserScript==
```
par
```
// ==UserScript==
// @name         JKLM Overlay Officiel
// @namespace    http://tampermonkey.net/
// @version      0.1
// @description  Bombparty Overlay + JKLM autolinker
// @author       Macadelic
// @match        https://jklm.fun/*
// @match        https://jklm.macadelic.wtf/*
// @match        https://*.jklm.fun/games/bombparty/
// @match        https://minerva.jklm.macadelic.wtf/games/bombparty/
// @grant        none
// ==/UserScript==
```


Vous devrez normalement obtenir:

![ici](https://dl.dropboxusercontent.com/s/xst4jz91ecrnspd/Screenshot_1.png)

Puis faire CTRL+S pour sauvegarder