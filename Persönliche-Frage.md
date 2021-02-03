# Personalization Question Component

Diese Komponente dient dazu, dem Nutzer über eine Frage mit mehreren Antwortmöglichkeiten, auf seine Interessen zugeschnittene Inhalten darzustellen. Sie besteht aus einer Frage und mehreren Antwortmöglichkeiten in Form von Bildern.
Der Klick auf eine Antwortmöglichkeit führt zu einer anderen Komponente mit Inhalten zu diesem Thema.

## Aufbau

Die Komponente besteht aus einem `questionText: String`, welcher den Text der Frage und einem `answers: Array`, welches die Antwortmöglichkeiten darstellt.

Die Antwortmöglichkeiten bestehen wiederum aus
* `answerText` - Antworttext
* `imagePath` - Pfad zum Bild der Antwort
* `articleUrl` - Url zur aufzurufenden Komponente
* `cssClass` - CSS-Klasse zur Positionierung des Bildes

## Verwendung

## Hinweise
