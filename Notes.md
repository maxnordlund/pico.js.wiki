## Notes
Need to handle multiple implementation for the same method/property, such as
the universal `constructor` property. (This one might not work though.)

Also think about which non-standard/extra methods should exists. Currently I
have `on`/`off`/`once` for events. Maybe also `trigger` or `emit`.

Test if `concat` keeps special prototype. Nope, back to the drawing board.

Jag tror att setPrototypeOf är nog bäst trots allt. Dock behöver jag fixa alla
metoder från Array.prototype så att dessa returnera Pico arrayer.

Saker som behöver finnas kvar/undatas är `length`, `constructor` plus kanske
några andra till. För dessa kan jag lägga till `$length` osv som kommer funka
som vanliga getters. Alltså returnera en Pico lista med `length` från alla
element.

Jag vill också kopiera över statiska metoder från Array/HTML... till Pico. Dock
är jag lite osäker på hur detta ska gå till.

Hur mycket polyfill ska jag kräva? Aka hur mycket vill jag stödja? Tänker nog
att jag vill ha typ hela core.js/polyfill.io så att jag har det mesta. Just nu
så behöver jag setPrototypeOf som ju är rätt ny, så kanske inte så konstigt med
resten som krav. Men lite galet att dra in något så stort för att Pico ska
funka...

------

För att stödja olika implementationer av samma metod så tänker jag en karta
från metodnamn till klasser som har denna metod.

Fast å andra sidan kan jag ju bara köra på duck-typing. Alltså bara kolla om
metoden finns när jag ska kalla på den och i så fall köra.

```javascript
function method(name) {
  return function() {
    return this.filter((it) => typeof it[name] === "function")
      .map((it) => it[name].apply(it, arguments))
  }
```

Problemet kommer med getters/setters. Då behöver jag veta vilka klasser som
stödjer vad. Men dessa kanske kan lösas på annat sätt.
Det verkar som om `valueOf` metoden löser detta delvis. Det funkar klockrent
för primitiva typer och operatorer men inte för objekt, såsom Array. Så just nu
tror jag att man får kalla på `valueOf` om man vill vara säker på att få en
lista, för de metoder som också är getters. Exemplevis `select` eller `start`
som är både ock, alltså `$("...").select.valueOf().forEach(...)` eller
`$(...).select(...)`.

$("input").value -> ["as", 12, 23]
$("input").value.every(...)

$("div").children.forEach(function(it) { console.log("got", it) })

$("input") instanceof Array
Array.isArray(...)

$("input").once("change", console.log.bind(console, "first time any input changed"))