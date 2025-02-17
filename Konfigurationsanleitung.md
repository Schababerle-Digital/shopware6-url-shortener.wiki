Searching for the [english version](https://github.com/Schababerle-Digital/shopware6-url-shortener/wiki/Configuration-guide)?
***

# URL Shortener

Willkommen zur Konfigurationsanleitung für den erweiterten URL Shortener von schababerle.digital.

# Installation

Sie können die Standardmethode zum Installieren von Plugins in Ihrem Shopware 6-Shop verwenden. Weitere Informationen finden Sie in der offiziellen [Shopware 6-Dokumentation](https://docs.shopware.com/en/shopware-6-en/extensions/myextensions).

# Verwendung

Das Erstellen einer Kurz-URL ist ziemlich unkompliziert. Nach der Installation finden Sie das URL-Shortener-Plugin im Abschnitt „Inhalt“ Ihres Shop-Admin-Backends.

## Alle Kurzlinks anzeigen

Wenn Sie den oben genannten Link aufrufen, finden Sie die Listenansicht aller Ihrer aktuellen Kurzlinks. Die Liste enthält sowohl pausierte als auch aktive Kurzlinks. Klicken Sie auf die Kurz-ID oder verwenden Sie das Kontextmenü am Ende jeder Zeile, um auf die Details eines Kurzlinks zuzugreifen. Wenn du einen neuen Kurzlink erstellen möchtest, verwende einfach den blauen Button oben („Hinzufügen“).

## Kurzlink erstellen

In der Listenansicht verwende den blauen Button „Hinzufügen“, um einen neuen Kurzlink zu erstellen. Im nächsten Schritt kannst du folgende Eigenschaften festlegen:

| Eigenschaft | Zweck | Obligatorisch |
|--|--|--|
| Kurz-ID | Hier kannst du einen benutzerdefinierten Kurzlinknamen festlegen oder mit dem Button „Zufällige Kurz-ID generieren“ eine zufällige Kurz-ID erstellen. Die Kurz-ID wird in deinem Kurzlink zur Identifizierung verwendet. | ja |
| Name | Gib einen Namen ein, um deinen Kurzlink unter den anderen zu identifizieren. Z.B. Wenn Sie beispielsweise einen Kurzlink für eine bestimmte Marketingkampagne erstellen möchten, könnten Sie ihn „20250217_Baseball-Kampagne“ nennen. | ja |
| Beschreibung | Hier können Sie Ihrem Kurzlink eine Beschreibung hinzufügen. | nein |
| Zieltyp | Das Plugin ermöglicht es Ihnen, direkt auf eine URL oder alternativ auf eine Entität in Ihrem Shop zu verlinken. Sie können daher zusätzlich zur direkten URL auf ein Produkt oder eine Kategorie verlinken. | ja |
| Regel | Wenn Sie den Zugriff auf Ihren Kurzlink einschränken möchten (z. B. dass er nur für einen bestimmten Zeitraum zugänglich ist), können Sie den leistungsstarken Regelgenerator von Shopware 6 verwenden. Erstellen Sie eine Regel nach Ihren Anforderungen und fügen Sie sie in diesem Dropdown-Feld Ihrem Kurzlink hinzu. | nein |
| Statuscode | Sie können entscheiden, welcher Statuscode verwendet wird, wenn ein Benutzer zum Ziel Ihres Kurzlinks weitergeleitet wird. Mögliche Statuscodes sind 301, 302, 307 und 308. Lesen Sie mehr über Weiterleitungsstatuscodes [hier](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages). | ja |
| Aktiv | Du kannst den Status Deines Kurzlinks festlegen. Damit kannst Du einen Kurzlink vorab erstellen und später aktivieren oder einen Kurzlink vorübergehend deaktivieren. | |

Nachdem Du Deinen Kurzlink erstellt hast, findest Du ihn unter folgender URL:
https://www.dein-shop.com/_short/IHRE_KURZ_ID

## Kurzlink löschen

Wenn Dein Kurzlink nicht mehr benötigt wird, kannst Du ihn über das Kontextmenü in der Listenansicht löschen. Nach dem Löschen wird einem Benutzer anstelle einer Weiterleitung eine 404-Seite angezeigt. **Profi-Tipp**: Deaktiviere Deinen Kurzlink, anstatt ihn zu löschen. So kannst Du sehen, ob er über die Deaktivierung hinaus verwendet wird.

# Statistiken

Du kannst die Verwendung Deiner Kurzlinks sehen, indem Du die Detailseite eines Kurzlinks aufrufst. Oben auf der Seite finden Sie ein Diagramm mit einer Visualisierung aller Ihrem Kurzlink zugeordneten Ereignisse.