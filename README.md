# AI Sales & Lead Qualification Engine (n8n)

Automatyzacja procesu kwalifikacji leadów B2B w **n8n Cloud**, łącząca scraping stron WWW, ustrukturyzowaną analizę LLM (Groq API), zapis do CRM w Google Sheets, routing decyzyjny na 4 ścieżki, podejście *human-in-the-loop* (szkice odpowiedzi zamiast ślepej auto-wysyłki) oraz dedykowaną obsługę błędów.

---

## Przepływ danych i architektura

```mermaid
flowchart LR
    A["Formularz B2B"] --> B["Normalizacja danych"]
    B --> C["Scraping WWW - Jina AI"]
    C --> D["Kwalifikacja AI - Groq LLM"]
    D --> E["Parsowanie JSON"]
    E --> F["CRM - Google Sheets"]
    F --> G{"Switch: segment"}
    G -->|HOT| H1["Utworzenie oferty - Google Docs"]
    H1 --> H2["Wypełnienie oferty - Google Docs"]
    H2 --> H3["Rezerwacja spotkania - Google Calendar"]
    G -->|WARM| W1["Szkic odpowiedzi - Gmail Draft"]
    G -->|COLD| K1["Szkic odpowiedzi - Gmail Draft"]
    G -->|Fallback| FB["Logi_Bledow - Google Sheets"]
    ERR["Global Error Trigger"] --> E1["Logi_Bledow - Google Sheets"]
    E1 --> E2["Alert - Gmail Draft"]
```

### Podgląd głównego workflowu
![Architektura głównego workflowu n8n](Assets/Zrzut%20ekranu%202026-12-20%20o%2018.56.19.png)

### Przykładowe wyniki w CRM (dane demonstracyjne `.example`)
![Przykładowy widok arkusza CRM](Assets/Zrzut%20ekranu%202026-12-20%20o%2019.16.57.png)

### Globalna obsługa błędów (`Error Handler`)
![Workflow obsługi błędów w n8n](Assets/Zrzut%20ekranu%202026-12-20%20o%2019.18.39.png)

---

## Stos technologiczny

* **Orkiestracja:** n8n Cloud
* **LLM:** Groq API (`openai/gpt-oss-120b`, `temperature: 0`, wymuszony format `json_object`)
* **Wzbogacanie danych:** scraping treści strony klienta przez Jina AI (`HTTP Request`)
* **Integracje Google Workspace:** Google Sheets (CRM + logi błędów), Google Docs (automatyczny szkic oferty), Google Calendar REST API (rezerwacja rozmowy), Gmail OAuth2 (szkice odpowiedzi *draft*)
* **Bezpieczeństwo i odporność:** `retryOnFail: true` (`waitBetweenTries: 3000 ms`), poświadczenia w n8n Credentials (`httpHeaderAuth` / OAuth2), gałąź `Fallback` + osobny opublikowany `Error Handler`

---

## Jak działa proces krok po kroku

1. **Formularz dla klienta (`On form submission`)** — przyjmuje dane firmy, adres strony WWW, budżet oraz opis potrzeby biznesowej.
2. **Normalizacja (`Edit Fields`)** — porządkuje format pól (m.in. usuwa zbędne spacje i znaki nowej linii).
3. **Scraping WWW (`HTTP Request`)** — pobiera kontekst oferty ze strony firmy w formacie tekstowym/Markdown.
4. **Kwalifikacja AI (`Groq API`)** — ocenia leada (`lead_score` 0–100), przypisuje segment (`HOT` / `WARM` / `COLD`), określa branżę, diagnozuje kluczowy problem oraz generuje szkic oferty i pytania na rozmowę odkrywającą.
5. **Parsowanie i logowanie do CRM (`Google Sheets`)** — zapisuje znormalizowany wynik do arkusza `CRM_Leady_2026`.
6. **Routing (`Switch`)**:
   * **HOT:** utworzenie i wypełnienie oferty B2B w Google Docs + rezerwacja terminu rozmowy w Google Calendar (`POST`).
   * **WARM / COLD:** spersonalizowany szkic odpowiedzi w Gmailu (`Create a draft`) — **celowo jako szkic do szybkiej weryfikacji człowieka (*human-in-the-loop*)** przed wysyłką do klienta.
   * **Fallback:** zapis nietypowych lub niepoprawnych wartości segmentu do zakładki `Logi_Bledow`.
7. **Globalna obsługa błędów (`Error Handler`)** — osobny workflow z `Error Trigger`, który przy awarii produkcyjnej dopisuje szczegóły błędu (`czas_bledu`, `nazwa_workflow`, `wezel_bledu`, `komunikat_bledu`, metadane wykonania) do `Logi_Bledow` i tworzy alert w Gmailu.

---

## Wyzwania napotkane podczas budowy i wdrożone poprawki

* **Niespójny schemat JSON i wielkość liter w JS:** model zwracał klucz ze spacją na końcu (`"Kluczowy_problem "`), a różnice typu `segment` vs `Segment` kierowały leady `WARM` do niewłaściwego statusu. Poprawiono mapowanie i ujednolicono nazewnictwo pól.
* **Ukryte znaki nowej linii (`\n`) za wyrażeniami `{{ }}`:** powodowały nieprzechodzenie warunku `is equal to` w węźle `Switch` i kierowanie leadów `HOT` do `Fallback`. Zdiagnozowano przez `JSON.stringify()`, oczyszczono wartości wejściowe (`.trim().toUpperCase()`) i usunięto zbędne entery po nawiasach.
* **Rozjazd mapowania w Google Sheets:** zmiana nazwy kolumny (`link_oferty` → `szkic_oferty`) wymagała odświeżenia schematu mapowania w węźle zapisu.
* **Blokada podpięcia `Error Workflow`:** n8n nie pozwala przypiąć nieopublikowanego workflowu jako produkcyjnego handlera błędów — rozwiązanie wymagało osobnej publikacji `Error Handler — AI Sales Engine`.

---

## Struktura repozytorium

* `Workflow/ai_lead_qualification_engine.json` — główny workflow (poświadczenia i dane testowe wyczyszczone)
* `Workflow/error_handler.json` — dedykowany workflow obsługi błędów
* `Assets/` — zrzuty ekranu schematów (`18.56.19`, `19.18.39`) oraz przykładowego widoku CRM (`19.16.57`)

---

## Jak uruchomić u siebie

1. Zaimportuj oba pliki z katalogu `Workflow/` do swojej instancji n8n (*Workflows → Import from File*).
2. Skonfiguruj poświadczenia w n8n:
   * `Header Auth` dla Groq API (`Name: Authorization`, `Value: Bearer <KLUCZ_GROQ>`),
   * Google OAuth2 dla Sheets, Docs, Gmail oraz Calendar.
3. Utwórz arkusz Google Sheets z zakładkami `Leady` i `Logi_Bledow` oraz wskaż własny folder docelowy na Google Drive.
4. Opublikuj `Error Handler`, podepnij go w ustawieniach głównego workflowu (*Settings → Error workflow*), a następnie opublikuj główny workflow.
5. Wyślij zgłoszenie testowe przez formularz i zweryfikuj wynik w CRM, Docs/Calendar lub Gmail Drafts.

---

## Znane ograniczenia i kierunek rozwoju (V2)

* **Czyszczenie URL przed scrapingiem:** planowana walidacja pustego pola `strona_www`, uzupełnianie brakującego `https://` i obcinanie parametrów reklamowych (np. `gad_source`, `gclid`).
* **Link do Google Docs z powrotem w CRM:** dopisanie URL utworzonej oferty bezpośrednio do wiersza leada w `Google Sheets` po kroku `HOT`.
* **Deduplikacja leadów:** przejście z `Append Row` na `Append or Update` po adresie e-mail firmy.
* **Kanał alertów błędów:** przełączenie węzła Gmail w `Error Handler` z `Draft` na wysyłkę (`Send`) lub powiadomienie Slack/Telegram.

---

## Bezpieczeństwo i dane testowe

Pliki `.json` zostały oczyszczone przed publikacją — wszystkie klucze API i tokeny przechowywane są wyłącznie w *Credentials* n8n (eksport zawiera jedynie puste referencje i nazwy poświadczeń). Przykładowe rekordy w zrzutach ekranu wykorzystują fikcyjne dane i zarezerwowaną domenę `.example`.
