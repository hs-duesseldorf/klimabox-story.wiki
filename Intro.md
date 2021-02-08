# Scrolltrigger
## Imports
`import {gsap} from 'gsap';` wird benötigt, um die GreenSock komponenten zu importieren.
***

`import ScrollTrigger from 'gsap/ScrollTrigger';` wird benötigt, damit der ScrollTrigger geladen wird

## Initialisierung
Damit man den ScrollTrigger nutzen kann, muss man in der Funktion ngOnInit() das Registrieren des Scrolltriggers aufrufen `ngOnInit(): void { 
   gsap.registerPlugin(ScrollTrigger);
   this.scroll();
  }` in der Funktion this.scroll(); kommt die logik rein

***

## Benutzung