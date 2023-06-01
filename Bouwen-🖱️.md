# Bouwen 

## Alles installeren 
We hebben al onze bestanden overgezet naar onze nieuwe repo en werkte dus verder in ons vorige project. 

## .gitignore
Uiteraard hebben we weer gitignore gebruikt, zodat we niet honderden packages hoeven te committen naar github. 

## Chatbox 

In deze leertaak zijn we eigenlijk vooral bezig geweest met het bouwen van de chatbox. Op onze website is de chatbox ervoor bedoeld dat ouders onderling hun ervaring kunnen delen met elkaar. Dit is de code:

```html
  <section class="section-chatbox">
    <div class="chatboxsection">
      <h1>Vini Mini Chatroom</h1>
      <ul></ul>

      <form>
        <label class="gebruikersnaamtitle" for="Bericht">Bericht</label>
        <input
          type="text"
          name="tekst"
          placeholder="type hier..."
          autocomplete="off"
        />
        <button alt="verzend-button" class="button-chatbox">
          <img src="/send.svg" alt="verzend-button" alt="" srcset="" />
        </button>
      </form>
    </div>
  </section>
</main>
```
