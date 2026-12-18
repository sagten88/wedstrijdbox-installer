# Wedstrijdbox installeren op Proxmox

Met Wedstrijdbox analyseer je handbalwedstrijden met je team: schoten tellen en tekenen tijdens het terugkijken, cijfers
per speelster en keeper, en een overzicht per tegenstander. Wedstrijdbox zit in een **gesloten test**. Deze repository
bevat alleen het installatiescript; de code zelf is nog privé. Meedoen? Lees hoe het werkt op
[agtenhosting.com/tools/wedstrijdbox](https://agtenhosting.com/tools/wedstrijdbox/).

## Installeren

Open de shell van je Proxmox-host (als root) en voer uit:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/sagten88/wedstrijdbox-installer/main/install.sh)"
```

Het script:

1. vraagt een paar dingen (containernummer, opslag, geheugen, netwerk), met standaardwaarden;
2. maakt een Debian 13-container (1 kern, 512 MB, 8 GB);
3. maakt een sleutel waarmee deze server de code mag **lezen**. **Stuur die sleutel naar de beheerder**, via
   [het contactformulier](https://agtenhosting.com/contact/?your-subject=Meedoen%20aan%20de%20Wedstrijdbox-test);
   zodra die hem heeft toegevoegd, druk je op Enter en gaat de installatie verder;
4. installeert Node.js en alleen een versie met een geldige handtekening van de beheerder;
5. stelt automatische updates in en toont het adres en de **installatiecode**.

## Na de installatie

- Open het adres dat het script toont (poort 3400) en maak met de installatiecode het account van de beheerder.
- Voeg de anderen toe bij **Instellingen**.
- Wedstrijdbox werkt alleen op je **thuisnetwerk**.
- **Updates** gaan elke nacht vanzelf. Uitzetten of zelf bijwerken kan bij **Instellingen > Updates**, of in de
  container met `wedstrijdbox-update install`.

## Gemaakt met Claude

Wedstrijdbox en dit script zijn gebouwd met [Claude](https://claude.com/product/claude-code), de AI van Anthropic.
Agten Hosting bepaalt wat er gebouwd wordt, test het, en ondertekent en publiceert elke versie.

Copyright © 2026 Agten Hosting.
