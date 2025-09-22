# Finansiell Analyse: Equinor vs Ørsted (2012-2024)

*Hvordan har Equinors og Ørsteds økonomiske utvikling sett ut i de siste ti årene, og hvordan kan vi forutsi fremtidig omsetning og resultat?*

## 📊 Prosjektbeskrivelse

Dette prosjektet analyserer den finansielle utviklingen til to store nordiske energiselskaper:
- **Equinor** - Norsk olje- og gasselskap i energiomstilling
- **Ørsted** - Dansk fornybar energiselskap (havvind)

Analysen dekker perioden 2012-2024 og inkluderer prognoser frem til 2030 basert på tidsserie-modellering.

## 🎯 Forskningsspørsmål

**Hovedspørsmål:** Hvordan har Equinors og Ørsteds økonomiske utvikling sett ut i de siste ti årene, og hvordan kan vi forutsi fremtidig omsetning og resultat?

**Delspørsmål:**
1. Hvordan har omsetning og nettoresultat utviklet seg for begge selskaper?
2. Hvilke forskjeller er det i profitmarginene mellom selskapene?
3. Hvordan påvirker ESG-risiko den finansielle ytelsen?
4. Hva kan vi forvente av fremtidig utvikling basert på historiske data?

## 📁 Prosjektstruktur

```
equinorvsorsted/
├── README.md                    # Denne filen
├── equinor.ipynb               # Hovedanalyse (Jupyter Notebook)
├── equinor_financials.csv      # Equinor finansdata (2012-2024)
├── orsted_financials.csv       # Ørsted finansdata (2015-2024)
├── plots/                      # Genererte visualiseringer
│   ├── equinor_revenue_netincome.png
│   ├── equinor_profit_margin.png
│   ├── Equinor_vs_Orsted_Revenue.png
│   └── profit_margin_comparison.png
└── predictions/                # Prognosemodeller og resultater
    ├── equinors_revenue_forecast.png
    ├── equinors_netincome_forecast.png
    ├── orsted_revenue_forecast.png
    └── orsted_earnings_forecast.png
```

## 🔍 Hovedfunn

### Equinor (2012-2024)
- **Omsetning:** Fra $44.7B (2012) → $150.8B (2022) → $103.8B (2024)
- **Volatilitet:** Store svingninger knyttet til oljepriser
- **Rekordår:** 2022 med $28.7B i nettoresultat
- **ESG-risiko:** Høy (37.2) - rang 52/277 i olje/gass-bransjen

### Ørsted (2015-2024)
- **Omsetning:** Varierer mellom $5.76B-$17.33B
- **Utfordringer:** Nedskrivninger i amerikanske havvindprosjekter (2023)
- **ESG-risiko:** Medium (24.5) - rang 157/618 i energibransjen
- **Fokus:** 100% fornybar energi

### Prognoser (2025-2030)
- **Equinor:** Stabil vekst forventet (116-146B USD omsetning)
- **Ørsted:** Utfordrende periode med potensielle tap

## 🛠 Teknisk Implementering

### Datakilder
- **Equinor:** Macrotrends.net (2012-2024)
- **Ørsted:** CompaniesMarketCap (2015-2024)
- **ESG-data:** Sustainalytics

### Metodikk
- **Prognosemodell:** Exponential Smoothing (statsmodels)
  - Additiv trend med demping
  - 6-års prognosehorisont (2025-2030)
- **Visualisering:** Matplotlib/Seaborn
- **Databehandling:** Pandas

### Teknologier
```python
pandas          # Datamanipulering
matplotlib      # Plotting
seaborn         # Statistisk visualisering
statsmodels     # Tidsserie-modellering
numpy           # Numeriske beregninger
```

## 📈 Kjernefunksjonalitet

1. **Dataimport og -rensing**
2. **Eksplorativ dataanalyse (EDA)**
3. **Komparativ analyse** (Equinor vs Ørsted)
4. **Profitmargin-beregninger**
5. **Tidsserie-prognoser**
6. **ESG-risiko vurdering**
7. **Visualisering og rapportering**

## 🚀 Kom i gang

### Forutsetninger
```bash
pip install pandas matplotlib seaborn statsmodels numpy jupyter
```

### Kjøring
```bash
# Klone repository
git clone [repository-url]
cd equinorvsorsted

# Start Jupyter Notebook
jupyter notebook equinor.ipynb
```

## 📊 Svar på Forskningsspørsmålet

**JA** - Prosjektet svarer godt på det opprinnelige spørsmålet:

✅ **Historisk utvikling:** Detaljert analyse av 10+ års finansdata  
✅ **Sammenligning:** Direkte sammenligning mellom Equinor og Ørsted  
✅ **Prognoser:** Kvantitative prognoser basert på tidsserie-modellering  
✅ **Kontekst:** ESG-risiko og bærekrafts-perspektiv  
✅ **Visualisering:** Tydelige grafer som viser trender og mønstre  

## 🔮 Konklusjoner

1. **Equinor** viser sterkere finansiell robusthet, men høyere ESG-risiko
2. **Ørsted** har lavere ESG-risiko, men møter kortsiktige utfordringer
3. **Energiomstilling** påvirker begge selskaper, men på ulike måter
4. **Prognosene** indikerer at Equinor kan opprettholde vekst, mens Ørsted må adressere lønnsomhetsutfordringer

## 📚 Datakilder og Referanser

- [Macrotrends - Equinor Financial Data](https://www.macrotrends.net)
- [CompaniesMarketCap - Ørsted Financial Data](https://companiesmarketcap.com)
- [Sustainalytics ESG Risk Ratings](https://www.sustainalytics.com)

## 📧 Kontakt

**Forfatter:** Ho Daniel Khuu 
**Dato:** September 2025  

---

*Dette prosjektet er utviklet for å forbedre egenskaper.*