# Entscheidungen: Kunde A, Kunde B, Datenschutz

Stand: 21.12.2026, Workshoptag. Erarbeitet von Louis mit Claude (KI). Keine Rechtsberatung.
Alles ohne Quelle ist **Annahme** oder **Hypothese**.

---

## 1. Kunde A bekommt einen Vorteil, Weitergeben ist freiwillig
**Frage der Gruppe:** Kann der Shop das Warten bis zu 7 Tage einfach in die AGB schreiben?

**Antwort: Nein, sehr wahrscheinlich nicht.**
- Beim Widerruf muss der Händler das Geld spätestens 14 Tage nach dem Widerruf zurückzahlen. Er darf damit warten, bis die Ware zurück ist oder der Kunde die Absendung nachweist (§ 357 BGB) [1][2].
- Von diesen Regeln darf nicht zum Nachteil des Verbrauchers abgewichen werden. Eine AGB-Pflicht „bis zu 7 Tage behalten und an Kunde B schicken“ wäre damit sehr wahrscheinlich unwirksam. Paragraf laut Kanzlei-Quelle § 360 Abs. 2 BGB [2], nach unserer Annahme heute § 361 Abs. 2 BGB. Wortlaut prüfen.
- Spielraum gibt es vermutlich bei freiwillig verlängerten Rückgabefristen (z. B. 30 statt 14 Tage). Annahme, nicht geprüft.

**Entscheidung:** Kunde A wählt bei der Anmeldung selbst:

| | Normal zurücksenden | Weitergeben |
|---|---|---|
| Wann geht das Paket los? | sofort | nach höchstens 3–5 Tagen (Händler stellt ein), sonst normal |
| Wann kommt das Geld? | wenn das Lager die Ware hat | beim Abgeben im Paketshop (Nachweis der Absendung) |
| Extra | – | Gutschein, z. B. 3 € (Annahme) |
| Aussteigen | – | jederzeit „Doch normal zurücksenden“ |

**Rechnung (alles Annahmen außer den Retourenkosten):** Rabatt für B 8 €, unsere Gebühr 2 €, Bonus für A 3 € ergeben zusammen 13 €. Dem stehen Retourenkosten von je nach Studie 11 € bzw. 19,51 € gegenüber [3]. Das passt ungefähr, muss aber pro Shop gerechnet werden.

**Testfrage:** Wählt A „Weitergeben“, wenn es Geld beim Abgeben und einen Gutschein gibt?

---

## 2. Kunde B bekommt eine Glocke
**Idee der Gruppe (Louis):** Auf der Produktseite kann B eine Glocke aktivieren: „Benachrichtige mich, wenn es den Artikel als Retoure gibt.“

**Warum das stark ist:**
- Es entsteht eine Warteliste. Meldet A eine Retoure an, gibt es oft schon einen Käufer, und A muss kaum warten. Das entschärft das größte Problem von Kunde A (Hypothese).
- A sieht bei der Anmeldung „4 warten schon“. Das macht Weitergeben attraktiver (Hypothese).
- Der Händler sieht in der Übersicht, wie viele Kunden auf Retouren warten. Das ist Nachfrage, die er sonst nicht kennt.

**Datenschutz dazu:** Für Benachrichtigungen per E-Mail oder Push braucht es eine Einwilligung von B, bei E-Mail üblich mit Bestätigungsmail (Double-Opt-in). Annahme, prüfen.

**Testfrage:** Wie viele Besucher aktivieren die Glocke?

---

## 3. Datenschutz beim Versand: A darf die Daten von B nicht sehen (und umgekehrt)
**Anforderung der Gruppe (Louis):** Kunde A darf Name und Adresse von Kunde B nicht sehen.

**Das Problem:** Auf einem normalen Paketlabel steht die Adresse des Empfängers. Wenn A das Paket an B schickt, könnte A sie lesen.

**Lösungsideen (alle Hypothesen, mit Paketdiensten klären):**
1. **Abgabe per Code:** A bekommt nur einen Code oder QR-Code. Das Label druckt und klebt der Paketshop, A sieht nur den Code. Offen: Ob ein Paketdienst das für Sendungen an Privatadressen anbietet und ob A das Label beim Aufkleben trotzdem sieht.
2. **Lieferung an Abholstation oder Paketshop von B:** Statt der Wohnadresse steht nur eine Abholstation auf dem Label. Das verrät deutlich weniger über B.
3. **Absender ist der Shop:** Auf dem Label steht der Shop als Absender, nicht A. So sieht auch B die Adresse von A nicht.
4. **Nur ein Weg für Nachrichten:** A und B schreiben nie direkt miteinander. Alles läuft über den Shop.

**Rechtlicher Rahmen (Annahmen aus der DSGVO, Artikel nicht abgerufen, prüfen):**
- Der Shop ist verantwortlich für die Daten seiner Kunden. Unsere App verarbeitet sie in seinem Auftrag. Dafür braucht es einen Vertrag zur Auftragsverarbeitung (Art. 28 DSGVO).
- Die Adresse von B an den Paketdienst für die Sendung von A zu geben, dient der Erfüllung des Kaufvertrags mit B (Art. 6 Abs. 1 lit. b DSGVO). B muss beim Kauf erfahren, dass die Ware von einem anderen Kunden kommt.
- So wenig Daten wie möglich: A bekommt nie Name, Adresse oder Telefonnummer von B (Art. 5 DSGVO, Datenminimierung).
- Daten in der EU speichern.

**Im Prototyp umgesetzt:** A sieht nur einen Abgabe-Code („Die Adresse steht nur auf dem Label“). Für den Pitch sagen wir ehrlich: Die genaue Umsetzung mit einem Paketdienst ist noch offen.

---

## Was im Prototyp jetzt drin ist (21.12.2026)
- **Kunde B:** Glocke auf der Produktseite. Sobald A die Retoure anmeldet, kommt eine Benachrichtigung „Der Projektor ist als Retoure da“.
- **Kunde A:** Wahl zwischen „Weitergeben + Gutschein“ und „Normal zurücksenden“, Hinweis „X warten schon“, Knopf „Doch normal zurücksenden“.
- **Händler:** Einstellungen für Rabatt, Bonus für A und maximale Wartezeit (3/5/7 Tage), Kachel mit der Warteliste, Testzähler für Glocke, Weitergeben, Normal zurück, Retoure gekauft und Neu gekauft, Knopf „Zähler auf 0“.

## Quellen (Abruf 21.12.2026, nur Suchtreffer gelesen)
1. § 357 BGB: https://www.gesetze-im-internet.de/bgb/__357.html
2. IT-Recht Kanzlei, Rückzahlung beim Widerruf: https://www.it-recht-kanzlei.de/widerrufsrecht-rueckzahlung-wie-schnell.html
3. t-online: https://www.t-online.de/digital/internet/id_85660274/online-handel-deutsche-schicken-knapp-500-millionen-artikel-zurueck.html und Öko-Test: https://www.oekotest.de/geld-versicherungen/500-Millionen-Artikel-wurden-2018-zurueckgeschickt-_600937_1.html (welche Quelle welchen Wert nennt, ist nicht eindeutig)
4. DSGVO (Verordnung (EU) 2016/679), amtlicher Text: https://eur-lex.europa.eu/eli/reg/2016/679/oj (nicht abgerufen, Artikelangaben prüfen)
