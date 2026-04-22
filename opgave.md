# Opgave: "Håndværker-Match" – Backend Systemintegration

## Case-beskrivelse: Hammer & Pensel Aps (Platformen "Håndværker-Match")

### Virksomhedsprofil
**Hammer & Pensel ApS** er en dansk startup grundlagt af to tidligere tømrermestre, der blev trætte af den uigennemsigtighed, der findes i byggebranchen. Virksomheden har base i Aarhus og har netop modtaget en investering til at udvikle platformen **"Håndværker-Match"**. Deres vision er at blive "håndværkerbranchens svar på Momondo", hvor kvalitet og pris mødes i et automatiseret workflow.

### Forretningsmålet
Traditionelt har kunder brugt ugevis på at ringe rundt til håndværkere for at få tilbud, mens håndværkere har brugt ubetalt tid på at køre ud og besigtige opgaver, de aldrig fik. Hammer & Pensel vil fjerne denne friktion ved at automatisere match-making-processen.

### Aktører & Workflow

1.  **Kunden (Bestilleren):** Opretter en sag i systemet med beskrivelse (f.eks. "Nyt køkkengulv, 20 m2"), postnummer og kategori.
2.  **Håndværkeren (Leverandøren):** Modtager notifikationer om relevante opgaver og afgiver et bindende bud i kroner (ekskl. moms).

### Den "Automatiske Auktion" (Kerneprocessen)
For at sikre hurtig eksekvering og fair konkurrence har Hammer & Pensel indført **"Reglen om Tre"**:
*   Systemet holder en opgave "åben", så længe der er færre end tre bud.
*   Så snart den tredje håndværker indsender sit bud, låses opgaven øjeblikkeligt.
*   Systemet skal herefter udføre en lynhurtig analyse:
    1.  Sammenligne de tre modtagne bud.
    2.  Identificere det billigste bud.
    3.  Udsende en mail til kunden med vinderens detaljer.
    4.  Udsende pæne afslag til de to øvrige håndværkere.

### Tekniske Ambitioner & Udfordringer
Hammer & Pensel forventer hurtig vækst, så løsningen skal prioritere:
*   **Skalerbarhed:** Håndtering af mange samtidige bud.
*   **Pålidelighed:** Fejl i én service (f.eks. mail) må ikke stoppe resten af systemet.

---

## Krav til opgaveløsningen

### 1. Arkitekturbeskrivelse
Du skal udarbejde en beskrivelse af systemets arkitektur. Denne del skal indeholde:
*   **Servicediagram:** En visuel eller tekstuel oversigt over de enkelte services (f.eks. Task Service, Bidding Service, Notification Service).
*   **Integrationsmønstre:** Beskrivelse af hvordan de forskellige services kommunikerer (f.eks. REST, Message Broker).
*   **Begrundelser** Giv begrundelser for dine valg af arkitektur og kommunikationsmønstre. Hvordan understøtter dine valg koncepter som løs kobling, resilience, etc. 

### 2. Implementation
Du skal implementere mindst **to af de services**, som din arkitektur beskriver. Implementationen skal ske i .NET (Web API).

**Eksempler på services du kan implementere:**
*   **Task Service:** Modtagelse og lagring af kundens opgavebeskrivelse.
*   **Bidding Service:** Modtagelse af bud og logik til at identificere, hvornår der er indsamlet tre bud.
*   **Notification Service:** Logik til at vælge det billigste bud og simulere afsendelse af en mail.

### 3. Tekniske krav
*   Brug af **Entity Framework Core** eller et tilsvarende persistenslag til lagring af data.
*   **Inter-service kommunikation:** Implementation af integration mellem dine to services (f.eks. via HTTP/HttpClient eller en Message Broker).
*   **Mail-simulering:** Mail-afsendelse kan simuleres ved at logge til konsollen eller skrive til en fil/database.
*   Du er velkommen til at anvende **Dependency Injection**.

---

## Aflevering og Bedømmelseskriterier
I bedømmelsen vil der blive lagt vægt på:
*   **Arkitektonisk forståelse:** Evnen til at argumentere for valg af teknologier og integrationsmønstre.
*   **Løskobling:** I hvor høj grad de valgte services fungerer uafhængigt af hinanden.
*   **Kodekvalitet:** Struktur, navngivning og korrekt brug af .NET mønstre.
*   **Fejlhåndtering:** Hvordan systemet håndterer fejl i integrationen (f.eks. hvis en service ikke svarer).
