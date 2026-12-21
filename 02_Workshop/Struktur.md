# Retouren-Idee: Was wir eigentlich lösen

Stand: 21.12.2026, Workshoptag. Erstellt mit Claude (KI), im Miro als KI-Beitrag markieren.
Grundlage: Beschreibung der Idee durch die Gruppe am 21.12.2026, `01_Recherche/Retouren-Weiterleitung.md`, `02_Workshop/Workshop-Kit.md`.
Alles ohne Quelle ist **Annahme** oder **Hypothese**.

---

## 1. Warum ihr euch verlauft
Ihr vermischt zwei Arten von Problemen:

| Art | Beispiele | Wann dran? |
|---|---|---|
| **Das Problem, das wir lösen** | Retouren kosten den Händler Geld und Aufwand, bei Dropshipping ist der Rückweg nach China praktisch unmöglich | **Jetzt.** Darum geht es im Design Thinking |
| **Probleme unserer Lösung** | Kunde A sitzt auf dem Paket, wann bekommt A sein Geld, wie lange warten, Betrug, Recht für Kunde B | **Später.** Für heute mit einer einfachen Regel festlegen oder als Risiko notieren |

Die zweite Liste ist kein Zeichen, dass die Idee schlecht ist. Sie gehört nur nicht in die Phase, in der ihr gerade steckt.

---

## 2. Die Idee in einem Satz
**Wenn ein Kunde eine Retoure anmeldet, bieten wir den Artikel im selben Shop als „Retoure kaufen“ mit Rabatt an. Kauft ihn jemand, geht das Paket direkt von Kunde A zu Kunde B, ohne Lager.**

- **Unser Kunde (zahlt):** der Shop-Betreiber.
- **Nutzer:** Kunde A (schickt zurück) und Kunde B (kauft günstiger).
- **Produkt:** eine Shopify-App im Hintergrund, die sich ohne IT-Projekt installieren lässt.
- **Wir verdienen:** Provision pro erfolgreich weitergegebenem Artikel (Vorschlag aus dem Workshop-Kit).

---

## 3. Entscheidung, die heute fallen muss: welcher Händler?
Im Workshop-Kit steht noch „Händlerin Hanna, Modelabel mit eigenem Lager“. Heute ist die Rede von Shopify-Dropshippern. Das sind zwei verschiedene Kunden mit verschiedenen Schmerzen:

| | Shop mit eigenem Lager | Dropshipper (Ware kommt direkt vom Lieferanten, z. B. aus China) |
|---|---|---|
| Was passiert heute mit einer Retoure? | Zurück ins Lager, prüfen, umpacken, wieder verkaufen | Rückversand nach China lohnt sich fast nie. Billige Artikel: Geld zurück und Kunde behält den Artikel. Teurere: an eine Adresse im Inland oder einen Retourendienstleister [1][2][3] |
| Was verliert der Händler? | Versand- und Bearbeitungskosten, je nach Studie ca. 11 € bzw. 19,51 € pro Retoure [4] | Oft den ganzen Artikel plus Erstattung (Hypothese, aus [1][2] abgeleitet) |
| Was bringt unsere Lösung? | Spart einen Versand und die Lagerarbeit | **Macht aus einem Totalverlust einen Verkauf**, und B bekommt die Ware in 1–2 Tagen aus Deutschland statt in Wochen aus China (Hypothese) |
| Kann er zahlen? | Ja, Kosten sind bekannt | Unklar, viele kleine Shops mit wenig Budget (Annahme). Provision nur bei Erfolg passt dazu |

**Empfehlung:** **Kleine Shopify-Shops ohne eigenes Lager (Dropshipping)** als erste Zielgruppe. Dort ist der Schmerz am größten (Artikel ist heute meist verloren), und die Abgrenzung zu It Goes Forward und toern, die eher Mode-Shops mit Lager ansprechen, ist klarer (laut Recherche H, Wettbewerb nicht im Detail geprüft).
Persona entsprechend anpassen: statt „Händlerin Hanna, Modelabel“ z. B. „Dropshipper Dennis, 26, betreibt nebenbei einen Shopify-Shop“ (Hypothese, durch Interview bestätigen).

---

## 4. Der Ablauf (eine Seite, für den Prototyp)
1. **Kunde A meldet die Retoure an** (im normalen Retourenportal von Shopify).
2. **Unsere App bekommt das mit.** Shopify meldet angefragte Retouren an Apps (Webhook `returns/request`, nur über die GraphQL-Schnittstelle) [5][6].
3. **Im Shop erscheint der Button „Retoure kaufen, X € günstiger“** auf der Produktseite. Nur solange eine Retoure dieses Artikels offen ist.
4. **Kunde B kauft.** A bekommt ein Versandlabel direkt an B.
5. **A bekommt sein Geld, sobald das Paket beim Paketdienst eingescannt ist.** Das ist nicht später als bei einer normalen Retoure, bei der erst das Lager den Eingang bestätigt (Hypothese).
6. **Findet sich in 7 Tagen niemand,** gilt die normale Regel des Shops (zurückschicken oder behalten lassen).
7. **Händler-Dashboard:** „Diesen Monat 23 Retouren weitergegeben, 410 € gerettet“ (Beispielzahlen).

---

## 5. Die offenen Probleme sortiert
### a) Für heute mit einer Regel festlegen (nicht diskutieren!)
| Frage | Regel für den Prototyp |
|---|---|
| Wie lange wartet A höchstens? | 7 Tage, dann normaler Ablauf. A hat in der Zeit keinen Mehraufwand |
| Wann bekommt A sein Geld? | Beim Einscannen des Pakets an B |
| Wie hoch ist der Rabatt? | Fester Betrag, den der Händler einstellt (z. B. so hoch wie seine Retourenkosten). Im Prototyp: 20 % |
| Wer verkauft an B? | Der Shop bleibt Verkäufer, B hat dieselben Rechte wie bei Neuware |
| Welche Artikel? | Keine Kosmetik, Unterwäsche, Lebensmittel |

### b) Im Test prüfen (das sind eure Hypothesen)
1. **Kunde B klickt auf „Retoure kaufen“**, obwohl der Artikel von einer Privatperson kommt. Größtes Risiko.
2. **Kunde A macht mit**, wenn das Geld nicht später kommt als sonst.
3. **Dropshipper wollen das**, weil sie heute den Artikel verlieren.

### c) Parken, im Pitch als „Haken“ nennen
Betrug durch A (leeres Paket), Zustand der Ware ohne Prüfung, Widerrufsrecht für B im Detail, zu wenige Käufer bei kleinen Shops, große Retourensoftware kopiert die Funktion. Warum toern vom Modell abgerückt ist (siehe Recherche H).

---

## 6. Ideenpriorisierung: andere Lösungen zum Vergleich
Laut Skript braucht ihr Top-3-Ideen. Hier fünf Varianten, die alle dasselbe Problem angehen. Bewertung ist eine **Einschätzung von Claude**, im Team per Punktevergabe überschreiben.

| # | Idee | Nutzen für Händler | Machbar als Prototyp heute | Neu gegenüber Konkurrenz |
|---|---|---|---|---|
| 1 | **Shopify-App „Retoure kaufen“-Button** (Kernidee) | hoch | hoch | mittel |
| 2 | **Retouren-Rechner:** zeigt dem Händler pro Retoure, ob Zurückholen, Behaltenlassen oder Weiterleiten am günstigsten ist | mittel | hoch | mittel |
| 3 | **Retouren-Marktplatz:** eine Seite, auf der Retouren vieler Shops gesammelt angeboten werden | mittel | mittel | niedrig (ähnlich Amazon Retourenkauf) |
| 4 | **A verkauft selbst weiter:** A bekommt einen Teil erstattet und stellt den Artikel automatisch auf Kleinanzeigen/Vinted ein | niedrig | mittel | hoch |
| 5 | **Lokaler Retourenpool** (Paketshop statt Paket) | mittel | niedrig | hoch, am 21.12. verworfen |

**Vorschlag Top 3:** 1 (Kernidee), 2 (kann als Funktion in 1 aufgehen: der Button erscheint nur, wenn Weiterleiten sich lohnt), 4 (als mutige Alternative).
**Weiter mit Idee 1.**

---

## 7. Prototyp: was ihr in 35 Minuten baut
Drei Bildschirme, mehr nicht:
1. **Produktseite im Shop (Sicht B):** normaler Preis und darunter „Retoure kaufen, 20 % günstiger, kommt direkt von einem anderen Kunden“.
2. **Retoure anmelden (Sicht A):** „Dein Artikel hat einen neuen Käufer. Hier ist dein Label, dein Geld kommt beim Einscannen.“
3. **Händler-Dashboard:** gerettete Retouren, gesparte Kosten, offene Angebote.

**Test mit der anderen Gruppe (15 Min.):** Bildschirm 1 zeigen, nichts erklären. Zählen, wer auf „Retoure kaufen“ klickt und was die Leute dazu sagen.

---

## 8. Was ihr wirklich wissen müsst (für Interviews heute)
- An Leute, die online kaufen: „Hast du schon mal bewusst etwas als Retoure oder B-Ware gekauft? Warum (nicht)?“
- An jemanden mit Shopify- oder Dropshipping-Shop (Bekanntenkreis, Praxisbetrieb): „Was passiert bei dir, wenn jemand etwas zurückschicken will?“

---

## Quellen (Abruf 21.12.2026, nur Suchtreffer gelesen, meist Anbieter-Blogs mit Eigeninteresse)
1. Dropified, Umgang mit Retouren im Dropshipping („Returnless“-Strategie): https://www.dropified.com/blog/how-to-take-care-of-returns-with-dropshipping
2. Doba, Retouren aus China im Dropshipping: https://www.doba.com/blog/start-dropshipping/how-to-start/mastering-dropshipping-returns-from-china-a-pro-guide-39001
3. Europäisches Verbraucherzentrum Deutschland, Rücksendung nach China: https://www.evz.de/en/topics/internet-shopping/online-shopping/returning-goods-china/
4. t-online zu Retouren 2018: https://www.t-online.de/digital/internet/id_85660274/online-handel-deutsche-schicken-knapp-500-millionen-artikel-zurueck.html und Öko-Test: https://www.oekotest.de/geld-versicherungen/500-Millionen-Artikel-wurden-2018-zurueckgeschickt-_600937_1.html (aus Recherche H übernommen; welche Quelle welchen Wert nennt, ist nicht eindeutig)
5. Shopify Developer Docs, Apps im Retourenprozess: https://shopify.dev/docs/apps/build/orders-fulfillment/returns-apps
6. Shopify Developer Community, Webhook bei Retourenanfrage: https://community.shopify.dev/t/returns-request-webhook/11890
