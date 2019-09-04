# 📫 VLK Mailer

##### Un Provider Nodemailer per 🚀 Strapi!

##### Indice:

- [🏗 Installazione](#-installazione)
- [⚙ Come si usa](#-come-si-usa)
  - [📌 Opzioni disponibili](#-opzioni-disponibili)
- [🎓 Esempi](#-esempi)
- [🔗 Links](#-links)

*powered by [VLK Studio](https://www.vlkstudio.com/)*



# 🏗 Installazione

Esegui questo comando nella stessa cartella dove è installato Strapi

```bash
npm i strapi-provider-email-vlkmailer
```

... quindi, riavvia strapi!

```bash
strapi develop
```

# ⚙ Come si usa

Nel pannello di amministrazione di strapi, vai su ***PLUGINS --> EMAIL*** e quindi sulle configurazioni del plugin, cliccando sulla *rotellina* (⚙).

Seleziona **VlkMailer** come email provider predefinito e compila il form inserendo le configurazioni della tua email (ad esempio *host, username, password, etc..*)!

*<u>That's all folks!</u>*

## 📌 Opzioni disponibili

- **to**: L'indirizzo email che riceverà l'email
- **from**: Il mittente dell'email
- **replyTo**: L'indirizzo a cui rispondere
- **subject**: Il soggetto dell'email
- **text**: Il testo dell'email (non HTML qui!)
- **html**: L'HTML, quindi il template vero e proprio!
- **secure**: Abilità SSL
- **pool**: Se è settato a *true* il provider userà pooled connections (di default è *false*) invece di creare una nuova connessione per ogni email
- **maxConnections**: Il numero di connessioni simultanee al tuo server SMTP (default è 5)

- **maxMessages**: Limita i messaggi inviati per ogni connessione (default è 100). Dopo che è stato raggiungo il limite *maxMessages* la connessione viene distrutta e ne viene creata una nuova.
- **rateDelta**: Definisce il periodo di tempo in millisecondi per il *rateLimit* (default è 1000, cioè 1 secondo)
- **rateLimit**: Limita i messaggi che possono essere spediti nel periodo di tempo specificato dal parametro *rateDelta*. Quando *rateLimit* viene raggiunto, l'invio dei messaggi viene messo in pausa fino alla fine del periodo di tempo. Questo limite è condiviso tra le varie connessioni, quindi se in una connessione viene raggiunto il limite, vengono tutte messe in pausa. Se *rateLimit* non è settato, il sending rate non è limitato!



# 🎓 Esempi

Se ad esempio vuoi spedire una email quando un nuovo utente si registra al tuo sito, vai nella cartella */api/member/models/Member.js* dove troverai il modello del tuo utente (La cartella potrebbe essere differenze a seconda del nome della risorsa che vuoi modificare, in questo esempio si chiama Member)

Quindi modifica il metodo **afterCreate** in questo modo:

```javascript
// After creating a value.
// Fired after an `insert` query.
afterCreate: async (model, attrs, options) => {
  const member = model.attributes;

  return await strapi.plugins['email'].services.email.send({
    to: member.email,
    from: 'info@youremail.com',
    replyTo: 'info@youremail.com',
    subject: 'Welcome!',
    text: `Welcome to our website, ${member.name}`,
    secure: true,
    html: '... the html of your email!'
  });
},
```

# 🔗 Links

- [VLK Studio](https://www.vlkstudio.com/)
- [Strapi website](http://strapi.io/)
- [Strapi community on Slack](http://slack.strapi.io)
- [Strapi news on Twitter](https://twitter.com/strapijs)