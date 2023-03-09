
# Kode dokumentation

## Globale Variabler
    myPage: number: current side for vis alle funktionen
    myAppElement: indeholder dom element med id=myApp

## CSS id & classes
    Id: showAllButtons
        myApp
        searchInput
        searchbutton

## setupShowAllButtons()
    Find vis alle knap I dom med id: showAllButtons
    Reset myPage til 1
    addEventListner skal kalde den fetchCharacterPage(myPage)

## fetchCharacterPage(myPage)
    Kald loadingScreen()
    Fetch fra api baseret på myPage URI https://api.disneyapi.dev/characters?page=myPage //husk at bygge som template string.
    Hvis vi har data, så kald showCharacterPage(data) med det data vi har fået. 
    Hvis vi ikke har data så vis bruger at der gik noget galt: kald showError med en (”fejl 40”) - mangler i flowchart

## setupNavButtons()
    createElements for begge knapper (dom elementer)
    addEventListener til elementer, der enten ligger en til eller trækker en fra myPage og kald FetchCharacterPage(myPage)
    append knapper til myApp

## showCharacterPage(array)
    Kald setupNavButtons()
    Kræver array med dataObjecter
    Map array vis name og imgURL med template string

## fetchMickyMouse()
    Kald loadingScreen()
    Fetch fra api baseret på id=4703: URI https://api.disneyapi.dev/characters/4703 
    Hvis vi har data, så kald showMickyMouse(data) med det data vi har fået. 
    Hvis vi ikke har data så vis bruger at der gik noget galt: kald showError med en (”fejl 40”) - mangler i flowchart

## showMickyMouse(data)
    Kræver dataObject med array
    Byg som template string.

## setupSearchName 
    mySearchInput: indeholder dom element med id=searchInput
    mySearchbutton: indeholder dom element med id=searchbutton
    addEventListener til mySearchbutton, der sender en string til fetchSearchName(string)

## SearchEvent()
    addEventListener som validerer at der er søgt et navn 
    Hvis vi har data, så kald fetchSearchName(string) med det data vi har fået. 
    Hvis vi ikke har data så vis bruger at der gik noget galt: kald showError med en (”fejl 40”) - mangler i flowchart


## fetchSearchName(string)
    Kald loadingScreen()
    Fetch fra api baseret på navn: URI https://api.disneyapi.dev/character?name= string ved hjælpe af filter character?params endpoint

## showSearchName(data)
    Kræver dataObject med array
    Byg som template string.

## loadingScreen ()
    Bygger en loading screen som vare i 2sec
    await new Promise(resolve => setTimeout(resolve, myLoadTime));
