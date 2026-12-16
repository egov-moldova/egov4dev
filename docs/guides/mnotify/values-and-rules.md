Această pagină listează valorile enumerărilor (`Priority`, `NotificationStatus`, `Channel`) folosite în câmpurile din [Referința API](api-reference.md#structuri).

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
| MCabinet | Notificarea este transmisă către EVO cabinet. |
