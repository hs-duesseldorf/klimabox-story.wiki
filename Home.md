Welcome to the klimabox-story wiki!

## Einarbeitung

Grundlagen in **HTML**, **CSS** und **JavaScript** bzw. **TypeScript** sind Voraussetzungen, um die klimabox-story weiter zu entwickeln.
Falls Nachholbedarf herrscht:
* [HTML](https://learnxinyminutes.com/docs/html/) 
* [CSS](https://learnxinyminutes.com/docs/css/)
* [JavaScript](https://learnxinyminutes.com/docs/javascript/)
* [TypeScript](https://learnxinyminutes.com/docs/typescript/)

Als Grundlegendes Framework für die Story, wird [Angular](https://v11.angular.io/docs) (_Aktuell Ver. 11.0.5_) verwendet. Alle Beteiligten welche noch **keine Erfahrung** mit Angular haben, sollen zur Vorbereitung das [Tutorial](https://angular.io/tutorial) selbstständig durcharbeiten.

## Verwendete Libraries

* [Bootstrap](https://getbootstrap.com/docs/5.0/getting-started/introduction/) (_Layout, Styling, etc._)
* [GSAP](https://greensock.com/docs/) (_Parallax Scrolling_)

## GitHub Pages Preview

Eine Preview der Story ist unter https://hs-duesseldorf.github.io/klimabox-story/ erreichbar. Um den aktuellen Entwicklungsstand über die Preview zur Verfügung zu stellen, ist wie folgt vorzugehen:

1. Installation der GitHub Pages CLI
```
npm install -g angular-cli-ghpages
```

2. Ausführen eines builds
```
ng build --prod --base-href "https://hs-duesseldorf.github.io/klimabox-story/"
```

3. Upload des Builds auf den gh-pages Branch
```
ngh --dir dist/klimabox-story
```

