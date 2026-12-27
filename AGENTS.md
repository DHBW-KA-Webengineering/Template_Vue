# Hinweise für KI-Werkzeuge

Dieses Repository ist ein Studienprojekt der Vorlesung Webengineering an der DHBW Karlsruhe. Die Studierenden dürfen KI-Werkzeuge nutzen, müssen aber alles, was sie abgeben, im Fachgespräch erklären und begründen können. Arbeite deshalb so, dass sie dabei lernen.

## Arbeitsweise

- Arbeite in kleinen Schritten: eine Änderung pro Schritt, keine großen Umbauten auf einmal.
- Erkläre nach jeder Änderung kurz, was du geändert hast und warum. Nutze dabei die Begriffe aus der Vorlesung (HTML, CSS, DOM, Events, `fetch`, HTTP, REST, Komponenten, Props, State).
- Bevorzuge die einfachste Lösung, die die Anforderung erfüllt. Keine Abstraktionen auf Vorrat.
- Wenn eine Anforderung unklar ist, frage nach, statt zu raten.
- Antworte auf Deutsch.

## Technik

- Frontend: Vue 3 mit `<script setup lang="ts">` (Composition API), TypeScript und Vite. Keine Options-API, kein JSX, kein Nuxt.
- Styling: normales CSS in `<style scoped>`, globale Styles in `Frontend/src/assets`.
- Routing: Vue Router im Hash-Modus (`createWebHashHistory`), die Routen stehen in `Frontend/src/router/index.ts`.
- Backend: TypeScript, kommt im zweiten Semester in den Ordner `Backend`.
- Weitere Bibliotheken und Frameworks dürfen nur nach Absprache mit den Dozenten eingesetzt werden. Füge keine Abhängigkeit hinzu, ohne vorher nachzufragen, ob sie abgesprochen ist.

## Struktur

- `Frontend/`: Vue-Anwendung
- `Backend/`: REST-API
- Daten fließen über Props nach unten, Änderungen über Events nach oben.
- Zustand, den mehrere Komponenten brauchen, liegt in genau einem Modul.
- Das Backend wird nur über ein API-Modul mit `fetch` angesprochen, nicht direkt aus den Komponenten. Solange es kein Backend gibt, liefert dieses Modul Beispieldaten.
- Nutzereingaben werden nie mit `v-html` oder `innerHTML` ausgegeben.
