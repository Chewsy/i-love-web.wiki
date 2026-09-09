Ik ben het zat dat ik backend niet goed genoeg begrijp en alhoewel de opleiding voornamelijk frontend gefocust is, wil ik op z'n minst basis backend functies zoals het inladen van data begrijpen.

---
**+page.server.js**

```
export async function load() {
    const url = `${endpointBase}/items/person?${cohortFilter}`;
    const res = await fetch(url);
    const { data } = await res.json();
```
1. de await in deze functie wacht op de promise
2. als de promise, het ophalen van de data in Directus, succesvol is (fullfilled), dan heeft de functie data op kunnen halen uit Directus. Als de promise rejected is, dan krijg je een error code terug.
3. await res.json() is ook een promise die wacht tot de `json()` functie de response omzet naar een object.

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

---
```
const persons = data.map((person) => ({
    ...person,
    image: person.mugshot
        ? `${endpointBase}/assets/${person.mugshot}`
        : person.avatar ?? null,
}));

return { persons };
```

1. `data` is een ruwe lijst met alle velden en waardes die Directus meegeeft waaronder velden die ik niet nodig heb voor mijn project.
2. `(person) =>` is een arrow functie die voor elk `person` object binnen de array in `data` de structuur aanpast en hier een nieuwe object van maakt.
3. `.map()` maakt hier een aparte lijst van en noemt die `persons`.
4. `...person` is de spread syntax en neemt alle velden van dit persoon object en plakt dit in een nieuwe object. In dit geval betekent het "pak alle velden uit het object en voeg een custom veld toe genaamd `image`"
5. de nieuwe veld `image` heeft een if/else statement:
	   a.  als de object een waarde heeft voor het veld `mugshot`, gebruik dit voor het veld `image`
	   b. anders gebruik de waarde in het veld `avatar` 
	   c. indien de object ook geen waarde voor avatar heeft, geef waarde `null` terug. In dit geval zou hier een fallback voor gemaakt moeten worden.
6. uiteindelijk wordt de nieuwe lijst als waarde van `persons` opgeslagen in `{ persons }`.
   
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax
   
---
**+page.svelte**

```
<script>
    import Card from "$lib/Card.svelte";
    let { data } = $props();
</script>
```
1. `import Card from "$lib/Card.svelte";` laadt de Card component in.
2. `let { data } = $props();` ontvangt een prop genaamd `data` dat uit de `load()` functie komt en definieert dit als variabele genaamd `data` binnen het huidige bestand.
   
```
   <main>
    <ul class="squad-list">
        {#each data.persons as person}   <!-- de toon-lus -->
            <li class="squad-list-item">
                <Card {person} />
            </li>
        {/each}
    </ul>
</main>
```
   1. de `{#each}` block gaat in een loop over elke object binnen de persons array die in de server gemaakt werd.
   2. binnen de `each` block wordt er per object een list element gemaakt.
   3. binnen de list elementen wordt de gerenderde Card component met ingeladen data gestopt.

https://svelte.dev/docs/svelte/each#Keyed-each-blocks