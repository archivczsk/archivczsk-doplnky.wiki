Prihlásenie na stránku sktonline je chránené pomocou reCaptcha, takže priame zadanie prihlasovacieho mena/hesla v doplnku už viac nie je funkčné. Pre používanie doplnku, je potrebné sa prihlásieť na stránku a zadať z nej cookie súbor s s menom `AVS`. Postup ako na to:
V prehliadači chrome si otvoríme nové inkognito okno a prejdeme na stránku https://online.sktorrent.eu/login
[[images/skt1.jpg]]
Vyplníme meno a heslo, zaškrtneme, že chceme zapamätať prihlásenie a prejdeme reCaptcha overením. Potom klikneme na "Prihlásiť sa"
[[images/skt2.jpg]]
Stlačíme Ctrl+Shift+I pre zobrazenie developerského rozhrania. Potom klikneme na ikonu so šípkami a následne Application
[[images/skt3.jpg]]
V ľavom menu vyberieme Cookies a konečne sa zobrazí AVS cookie, ktoré potrebujeme.
[[images/skt4.jpg]]
Jej hodnotu si skopírujeme a zatvoríme okno prehliadača `BEZ ODHLÁSENIA!`
Následne sa pripojíme cez ssh/telnet do prijímača a zadáme nasledujúci príkaz do príkazového riadku:
```
echo "xxx" > /usr/lib/enigma2/python/Plugins/Extensions/archivCZSK/resources/data/plugin.video.sktonline/avs.txt
```
kde miesto `xxx` vložíme cookie hodnotu z predchádzajúceho kroku. Doplnok by mal opäť fungovať pokiaľ platnosť cookie nevyprší.
