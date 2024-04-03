### Wat ga ik proberen te maken uit de projectboard:

- Als bedrijf wil ik een score voor een bepaalde SDG voor een bepaalde stakeholder kunnen opslaan
- De ondernemer kan per SDG de impact aangeven dat het heeft op de stakeholder.
- De ondernemer kan per stakeholder per gekozen SDG aangeven of dat een negatieve of een positieve impact is. Gebruik een schaal van -5 (heel negatief) tot +5 (heel positief).
- De directus database updaten dmv de feedback van vorige sprint.

### De conventies en principes:
- Indentations bij block elements met 1 tab
- Inline elements krijgen geen indentatie (door schrijven op dezelfde line)
- Classnames met 2 of meer woorden krijgen een - tussen de woorden
- JS namen zijn in camelCase
- CSS nesting moet gebruikt worden
- zodra een CSS bestand af is, minify het zoveel mogelijk.

### Wat is mijn Progressive Enhancement?
De selectie pagina voor SDG's is de PE. Hierbij heb ik in HTML een _core-functionality_ layer gemaakt, waarin de checkboxes gemaakt met een pictogram van de SDG's zodat het werkt op devices die geen JS of CSS supporten. 

Daarna heb ik dus met CSS een _presentation layer_ gebouwd, hier heb ik dus ook de lelijke checkboxes weggehaald en de pictogram als het ware de checkbox te maken en de submit button veranderd naar de huisstijl en vergroot.

Als laatst heb ik de _enhancements_ gemaakt met JS hierbij kreeg je een counter boven de checkboxes dat je geselecteerde SDG's optelde tot max.5, hierna kreeg je een error en werd de 6de unchecked.

### De bronnen die ik heb gebruikt voor deze sprint:
- [<input> types | MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input)
- [<form> element | MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)
- [Progressive Enhancement | ALISTAPART](https://alistapart.com/article/understandingprogressiveenhancement/)