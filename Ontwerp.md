Schetsen tijdens de sprint planning:

<img src="https://github.com/KaanKalmi/interactive-functionality/assets/144000125/884d09a7-e068-463d-99f5-41d354aba281" width=450px>

UI states:

<img src="https://github.com/KaanKalmi/interactive-functionality/assets/144000125/e8a2323f-b65d-4877-ba6c-06f199e223af" width=450px>

Design gebaseerd op:

![image](https://github.com/KaanKalmi/interactive-functionality/assets/144000125/fce90e5f-cead-4074-820f-bde3d34e4566)

![image](https://github.com/KaanKalmi/interactive-functionality/assets/144000125/ea70be74-1f17-4824-aeaa-9c9baac0845e)

***

### Interactie

Interactie die ik heb gemaakt: selecteren van SDG's (max. 5) en dit submitten naar de server voor een vervolg pagina waarbij je een score kan geven aan de SDG's.

**De code:**

```html
<h2> Select your SDG`s here</h2>
<p id="count">0 checkboxes selected</p>
<script defer src="script.js"></script>
<link rel="stylesheet" href="sdg.css">
<section class="sdg-container">
	<form method="POST" action="/">
		<% sdgs.forEach(function(sdg) { %>
			<label>
				<input type="checkbox" class="checkbox" tabindex="0" name="sdg" value="<%= sdg.number%>">
				<img src="https://fdnd-agency.directus.app/assets/<%= sdg.icon %>" alt="<%= sdg.title %>" class="sdg">
			</label>
			<% }) %>
				<input type="submit" value="Submit" class="btn">
	</form>
</section>
```

**Uitleg:**
Ik heb hier een partial gemaakt voor de sdg lijst, met daarboven de `<h2>` element die uitlegt wat je moet doen (SDG's kiezen), vervolgens heb ik een `<section class="sdg-container">` gemaakt zodat ik de `<form>` kon stylen en netjes kon laten zien met css (uitleg bij de CSS). 

Vervolgens heb ik voor elk SDG een `<label>`, `<input type="Checkbox">` en `<img>` gezet, hiermee kon ik dus voor alle 17 SDG's een label, checkbox en pictogram zetten op de site.

```css
#count{
    text-align: center;
}

.sdg-container{
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: row;
    flex-wrap: wrap;
    padding: 3em;
    margin: 2em;
}

.checkbox{
    opacity: 0;
}

.checkbox:focus + .sdg{
    border: 2px solid var(--primary-color);
}
.sdg{
    height: 175px;
    width: 175px;
    filter: saturate(25%);
    margin: .2em .2em;
}

input:checked + .sdg, .sdg:hover{
    filter: saturate(100%);
}

.btn{
    display: block;
    margin: auto;
    padding: 1em;
    width: 200px;
    text-align: center;
    background-color: var(--primary-color);
    color: var(--bg-color);
    font-weight: bold;
    border-radius: 12px;
    cursor: pointer;
    text-decoration: none;
}
```

**Uitleg:**
Ik heb hier in general alleen de coloring gedaan, de submit button een andere look gegeven en de SDG pictogrammen een lagere saturatie gegeven wanneer ze niet geselecteerd waren en zodra ze geselecteerd werden kwam saturatie omhoog naar 100.

```js
var checkboxes = document.querySelectorAll('input[type="checkbox"]');
var countElement = document.getElementById('count');
var selectedCheckboxesElement = document.getElementById('selectedCheckboxes');

function countCheckedCheckboxes() {
    return Array.from(checkboxes).filter(checkbox => checkbox.checked).length;
}

function updateCount() {
    var count = countCheckedCheckboxes();
    countElement.textContent = count + ' checkboxes selected';
}

checkboxes.forEach(checkbox => {
    checkbox.addEventListener('change', function() {
        if (countCheckedCheckboxes() > 5) {
            alert('You can only select 5 checkboxes at once.');
            this.checked = false;
        }
        updateCount();
        updateSelectedCheckboxes();
    });
});

updateCount();
updateSelectedCheckboxes();
```
**Uitleg:**
Hier is de JS nog redelijk simpel gehouden, hier heb ik 3 variabelen aangemaakt waarbij ik de inputs selecteer, de geselecteerde checkboxes en de counter.

Vervolgens heb ik een simpele counter gemaakt die kijkt naar welke checkboxes gechecked zijn en welke niet en die dan optelt tot max. 5 geselcteerde checkboxes, als he thoger is dan 5 krijg je een error te zien en word hij unchecked.

**Het eindresultaat:**

Default state:

<img src="https://github.com/KaanKalmi/interactive-functionality/assets/144000125/1ad474f0-9e9e-417b-96d4-96ef22f949b2" width=950px>

Wanneer je meer dan 5 checkboxes wilt selecteren:

<img src="https://github.com/KaanKalmi/interactive-functionality/assets/144000125/22d83786-ea7b-432f-bf27-d714e138916f" width=950px>
