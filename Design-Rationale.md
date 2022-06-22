# Debriefing
![170223155-e53e1810-88e4-457b-9083-01c2dcf327aa](https://user-images.githubusercontent.com/74137185/175001959-bc2f8b68-1f93-40a5-bd23-5ce19f1ba1cd.png)

![170223181-667cfdfd-e542-47a4-871d-d94f4cd3c3f5](https://user-images.githubusercontent.com/74137185/175002306-f9cbd334-bc12-4d00-9721-2229b0eae6a8.png)

# Probleem definitie
Wanneer mensen met pensioen gaan verandert er veel, ook hun eet- en beweeggewoontes. Vaak worden mensen na hun pensioen zwaarder. Dit extra gewicht is met name vetmassa, terwijl de spiermassa juist afneemt. Momenteel ontbreekt het aan effectieve, duurzame eet-en beweeginterventies voor mensen die met pensioen gaan. Een goede oplossingsrichting zou kunnen zijn, een app die een gepersonaliseerde en aantrekkelijke leefstijlinterventie bevat.

# De oplossing
Om dit probleem op te kunnen lossen, heb ik gekeken naar verschillende concepten die goed bij deze vraag aansluiten. Uiteindelijk ben ik gekomen op een app die een aantal verschillende onderdelen bevat het probleem in zijn geheel op te lossen. 

Zo begint de app met de intake die drie onderwerpen bevat; persoonlijke vragen, vragen over voeding en vragen over beweging.

<img width="260" alt="image" src="https://user-images.githubusercontent.com/74137185/175015629-5f615915-10fb-43dd-a657-406225550390.png">
<img width="262" alt="image" src="https://user-images.githubusercontent.com/74137185/175019826-7c4e7cab-3344-4f09-bbc9-46941c20d76b.png">
<img width="260" alt="image" src="https://user-images.githubusercontent.com/74137185/175019949-7d5cb019-5c63-4acf-bd97-a255533baed3.png">

Vervolgens komen uit deze vragen een lijst met resultaten. Aan deze lijst kan de gebruiker zien of hij/zij voldoet aan deze richtlijnen. Vervolgens kan de gebruiker drie van deze richtlijnen aanvinken om zich op te focussen.

<img width="260" alt="image" src="https://user-images.githubusercontent.com/74137185/175016337-4705c536-adfd-446d-8ab8-56fb9acd7a7d.png">

Als de gebruiker deze richtlijnen heeft aangevinkt, komt er een nieuw scherm waarbij de gebruiker de doelen van die dag kan selecteren, maar ook zelf kan opstellen. Zo worden de richtlijnen opgedeeld in kleine doelen, wat wel zo makkelijk is voor de gebruiker.

<img width="260" alt="image" src="https://user-images.githubusercontent.com/74137185/175017146-a6923df7-90e3-41a1-81f2-ffc06ef9ab2e.png">

Tot slot komt de gebruiker op het dashboard scherm, hier krijgt de gebruiker zijn tamagotchi te zien, die hij/zij fitter kan maken in die week. De gebruiker kan dit doen door de doelen te voltooien, maar, als er te weinig doelen worden behaald, kan de tamagotchi ook weer minder fit worden. Verder kan de gebruiker dus de doelen van die dag zien, zowel voltooid als nog niet voltooid. De gebruiker kan de nog niet voltooide doelen aanvinken. Verder krijgt de gebruiker een tip van een expert te zien en kunnen er notities worden toegevoegd.

<img width="260" alt="Schermafbeelding 2022-06-22 101945" src="https://user-images.githubusercontent.com/74137185/174980179-132170bd-080d-4752-86fb-7d606c5706c2.png">
<img width="260" alt="image" src="https://user-images.githubusercontent.com/74137185/175018855-7b55b4f7-65e2-40ff-ba36-e2d83619e2b1.png">
<img width="260" alt="image" src="https://user-images.githubusercontent.com/74137185/175019244-866316d6-6755-4112-b052-39e0849a0c43.png">
<img width="260" alt="image" src="https://user-images.githubusercontent.com/74137185/175019341-2a5d6bd3-63b1-454f-a765-a8b429b477f9.png">

# Uitleg code
## API
Om de intake vragen binnen te halen heb ik de API van Chippr kunnen gebruiken. Dit heb ik serverside gedaan met ```node-fetch```.

```javascript
app.get('/intake', (req, res) => {
  fetchJson(`https://fhir.mibplatform.nl/api/Questionnaires/2`)
  .then(function (jsonData) {
    res.render('intake', {
      data: jsonData
    })
  })
})
```

Vervolgens heb ik deze data met een ```foreach``` in EJS dynamisch kunnen laten genereren. Verder heb ik met een ```if statement``` de open vragen, meerkeuze vragen en meerkeuze vragen met meerdere antwoorden mogelijk kunnen onderscheiden.
```html
<% data.forEach(function(intakeData) { %>
                    <% if (intakeData.type == null) { %>
                        <fieldset id="<%- intakeData.id %>" class="fieldset">
                            <label for="<%- intakeData.id %>"><%- intakeData.text %> </label><br>
                            <input type="text" id="<%- intakeData.id %>" name="inputvalue" required><br>
                        </fieldset>
                    <% } else if (intakeData.type == "multiChoice") { %>
                        <fieldset id="<%- intakeData.id %>" class="fieldset">
                            <label for="<%- intakeData.id %>"><%- intakeData.text %> </label><br>
                            <div>
                                <% for( let i = 0; i < intakeData.answerOptions.length; i++ ) { %>
                                    <input type="radio" id="<%- intakeData.answerOptions[i].id %>" name="inputvalue" value="<%- intakeData.answerOptions[i].text %>">
                                    <label for="<%- intakeData.answerOptions[i].id %>"><%- intakeData.answerOptions[i].text %></label><br>
                                <% } %>
                            </div>
                        </fieldset>
                    <% } else if (intakeData.type == "multiOpenChoice") { %>
                        <fieldset id="<%- intakeData.id %>" class="fieldset">
                            <label for="<%- intakeData.id %>"><%- intakeData.text %> </label><br>
                            <div>
                                <% for( let i = 0; i < intakeData.answerOptions.length; i++ ) { %>
                                    <input type="checkbox" id="<%- intakeData.answerOptions[i].id %>" name="inputvalue" value="<%- intakeData.answerOptions[i].text %>">
                                    <label for="<%- intakeData.answerOptions[i].id %>"><%- intakeData.answerOptions[i].text %></label><br>
                                <% } %>
                            </div>
                        </fieldset>
                    <% } %>                    
                <% }) %>
```

## Intake
Om de intake op te delen in één vraag per pagina, heb ik met JavaScript en aantal functies gemaakt die ervoor zorgen dat er één vraag per keer de ```class visible``` krijgt. Ook wordt er gekeken naar wat voor onderwerp de vraag heeft, op basis daarvan wordt de theme color verandert. Als de gebruiker bij de eerste vraag is wordt de vorige button weggehaald, en als de gebruiker bij de laatste vraag is wordt de submit knop getoond.
```javascript
let count = 0

const hideAll = () => fieldsets.forEach( q => q.classList.remove("visible") )

const showNext = () => {
    prevBtn.style.display = 'block'
    if(count < total-1){
        count++
    }
    if(count == total -1) {
        nextBtn.style.display = 'none'
    }
  hideAll()
  fieldsets[count].classList.add("visible")

  themeColor()
}

const showPrev = () => {
    nextBtn.style.display = 'block'
    if(count > 0) {
        count--
    }
    if(count == 0) {
        prevBtn.style.display = 'none'
    }
  hideAll()
  fieldsets[count].classList.add("visible")

  themeColor()
}
```

## Tamagotchi
Tot slot wil ik een klein stukje van de code van de tamagotchi laten zien. Bij de onderstaande functie wordt er gekeken welke mood de tamagtochi heeft. Zo kan er gekeken worden welke state van de tamagotchi moet worden laten zien. De mood wordt bepaald door het fitnesslevel, die bij de functie verlaagd wordt. Dit gebeurt elke seconde door een ```setInterval```. Om het fitnesslevel te verhogen, moet de gebruiker de challenges voltooien. Zo wordt de tamagotchi als het ware fitter.
```javascript
const stand = () => {
    if (levend == true) {
        fitness = fitness - 10;
    }

    if (fitness > 400) {
        mood = 1;
        huidigeStand.textContent = "Fitness: " + (fitness)
    }
    if (fitness < 400) {
        mood = 2;
        huidigeStand.textContent = "Fitness: " + (fitness)
    }
    if (fitness < 200) {
        mood = 3;
        huidigeStand.textContent = "Fitness: " + (fitness)
    }
    if (fitness == 0) {
        mood = 4;
    }

    if (mood === 1) {
        document.querySelector("img").src = "images/" + vrolijk[welkPoppetje]
    }
    if (mood === 2) {
        document.querySelector("img").src = "images/" + neutraal[welkPoppetje]
    }
    if (mood === 3) {
        document.querySelector("img").src = "images/" + humeurig[welkPoppetje]
    }
    if (mood === 4) {
        document.querySelector("img").src = "images/" + dood[welkPoppetje]
        levend = false
    }
} 
```


