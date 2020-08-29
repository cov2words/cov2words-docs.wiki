## Amazon Lambda

!['test alt text'](https://lh3.googleusercontent.com/Rh8mxzMlUlBVvDK3luiat5Lw9J_wXn8v3RGbWYqLtNsOBx35MElPcnkp0ghsUFnPbUVbfVjRauxXEpEhi2Av2KgLMhEcgK289gkl2YFidXTAXYFKsmakztYOmSSmy_RK459SjVUPU-61_z7xjwtPYXoR8UH0tn0IyDVvN5eStbDiSWgmUFmczpjkAzA70BOHDLqnqg6_z4v4o9ERGXYel-wEJn8lVBJagAIXX1PuiLJ8feg1UIjLVB0RzO-Th_rTzkkcJaWw6gySvZbylj1kJMqwgACniGDZUUnoSyX-_vkECFJSJHugh8Ce7SEzgHLAbmmKPA7IZIfaMgkwYEwh6PdfQrSpYYssElKj7y8cfdDQAcZsmRh2qvupv1YkA9DPnTknlgsoE8aRwWZ1rKidFl5TlyNbFRYDw0-J5M26g96JGQfjjyONhsjNiEM-1dkjgSm0uYMV7bjnwxKKuWW5ugo8R80_4Ir_nX0AoQEv-Bi3TZO7nk3yA_yGyQV8S5RRckVqAgY1_qdyurUbEZBF7FDAC-IG-5I5ed3MZl7PurLwWRyWldhcufVW3Qf8bk8lKqdndEqg9YkZGBvufikqca_2MymOaAvi1P9diQZf5XFixy8uhmSoa8J8OEc4qRgyhUwZC7CFSb-jx5ID0eRzbQ_yrrBbhhvc2oRiEmBOooNNx3OPDiuhaC69PUoU)

Um Amazon Lambda einzurichten gehen wir genauso vor wie bei der Connect Instanz. Wir loggen uns in die Amazon Web Services ein und geben Lambda in die Suchfunktion ein. Anschließend folgt wieder ein geführter Leitfaden

- Region auswählen -> Frankfurt 
- Create function

Der Link zur Lambdafunktion, wird später beim Export des Fragebogens wichtig. Sie können Ihn entweder Zwischenspeichern oder hier her später zurück kehren.

### Lamdafunktion anlegen und Import aus Template

Um eine neue Funktion anzulegen klicken Sie auf neue Funktion

- Funktionsname: determineWordsForApp
- Laufzeit: Node.js  
- Funktion erstellen drücken

Anschließen muss folgender Text in die jason Datei kopiert werden: 
```javascript
{
	"rules": {
    ".read": "auth != null",
    ".write": false,
    "questionaire": {
      ".indexOn": "metadata/owner",
      ".read": "auth != null",
      ".write": "auth !=null",
      "$questionaire": {
        ".read": "data.child('metadata').child('owner').val() == auth.uid",
        ".write": "data.child('metadata').child('owner').val() == auth.uid"
      }
    }
  },

```
