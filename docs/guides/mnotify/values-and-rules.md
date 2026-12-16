Această pagină reunește informațiile de referință pentru [API-ul MNotify](api-reference.md) care nu descriu direct operațiile și structurile: valorile enumerărilor, regulile de validare a datelor și regulile privind conținutul mesajelor.

## Valori de referință

### Priority

| Membru | Descriere |
|--------|-------------|
| Medium | Notificarea nu are o importanță specifică. |
| Low | Importanța notificării este scăzută. |
| High | Importanța notificării este ridicată. |

### NotificationStatus

| Membru | Descriere |
|--------|-------------|
| Pending | Cererea de notificare a fost pusă în coada de transmitere. |
| Resolving | Destinatarii finali sunt în curs de identificare, iar preferințele lor sunt citite. |
| Sending | Notificarea finală este pregătită pentru a fi trimisă către destinatarul rezolvat și canalul de notificare identificat. |
| Sent | Notificarea a fost trimisă către canalul de notificare. |
| Delivered | Canalul de notificare a confirmat livrarea notificării. |
| Read | Destinatarul confirmă că a citit notificarea. |
| Cancelling | Cererea de notificare este în curs de anulare. |
| Cancelled | Cererea de notificare a fost anulată cu succes. |
| Failed | Cererea de notificare nu a fost transmisă tuturor canalelor destinatarilor (cu excepția canalului EVO cabinet). Cererea de notificare eșuată a eșuat, iar codul de eroare este inclus în răspunsul cu statusul notificării. |

### Channel

| Membru | Descriere |
|--------|-------------|
| Email | Canalul de livrare a notificării este e-mail-ul. |
| Web push | Canalul de livrare a notificării este browser-ul (web push). |
| EVO app | Canalul de livrare a notificării este o notificare push în aplicația EVO. Nu toate instituțiile au dreptul să trimită notificări push. |
| Telegram | Canalul de livrare a notificării este Telegram. |
| MCabinet | Notificarea este transmisă către EVO cabinet. |

## Reguli de validare

| Denumire câmp | Condiții de validare |
|------------|----------------------|
| IDNP | strict 13 cifre |
| Adresă de e-mail | caracter@caracter.caracter<br>adresele din domeniul .ru nu sunt permise |
| Atașamente per mesaj | maximum 20 |
| Dimensiunea atașamentului | maximum 10 MB per atașament |
| Lungimea câmpurilor mesajului (denumirea campaniei, subiect, corp, titlul și textul notificării push) | Consultați [Reguli privind conținutul mesajelor](#reguli-privind-continutul-mesajelor) |
| Anularea cererii de notificare | cererea de notificare nu poate fi anulată dacă:<br>- canalul de notificare nu suportă această operațiune<br>- notificarea a fost deja livrată |

## Reguli privind conținutul mesajelor

Aceste reguli se aplică cererilor de notificare (`POST /api/Notification`) și șabloanelor (`POST /api/Template`, `PUT /api/Template/{id}`).

### Limite de lungime

| Câmp | Limită |
|------|--------|
| Denumirea campaniei | 60 de caractere |
| Subiect | 41 de caractere |
| Body | 4000 de caractere |
| BodyShort | 800 de caractere |
| Titlul notificării push (web push, aplicația EVO) | 40 de caractere |
| Textul notificării push (web push, aplicația EVO) | 400 de caractere |

### HTML în corpul mesajului

Câmpul `Body` acceptă HTML. Folosiți doar tag-urile din lista de mai jos.

| Categorie | Tag-uri |
|-----------|---------|
| Text și structură | `<p>`, `<br>`, `<div>`, `<span>`, `<blockquote>`, `<hr>` |
| Formatare | `<strong>`, `<b>`, `<em>`, `<i>`, `<u>`, `<s>` |
| Titluri | `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>` |
| Liste | `<ul>`, `<ol>`, `<li>` |
| Link-uri | `<a>` |
| Tabele | `<table>`, `<caption>`, `<colgroup>`, `<col>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<th>`, `<td>` |

!!! warning "Fără CSS inline"
    Nu utilizați CSS inline. Atributele `style` sunt eliminate din mesaj înainte de livrare, astfel încât culorile, fonturile, spațierea și orice aranjare în pagină care depinde de acestea nu vor apărea la destinatar. Formatați conținutul doar cu tag-urile de mai sus.
