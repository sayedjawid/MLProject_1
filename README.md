# Projekt: Beslutsstöd för fastighetsvärdering i Kalifornien

Detta projekt syftar till att använda Machine Learning för att förutsäga medianvärdet på bostäder i Kalifornien baserat på geografiska och demografiska faktorer.

## 📊 Metod och Genomförande
Jag har genomfört ett fullständigt ML-flöde som inkluderar:
1. **Dataförståelse (EDA):** Analys av korrelationer där vi såg att `median_income` är den enskilt starkaste faktorn för huspriser.
2. **Feature Engineering:** Skapande av nya nyckeltal som `rooms_per_household` för att normalisera datan.
3. **Preprocessing:** Automatiserad hantering av saknade värden (imputation), skalning och hantering av kategoriska variabler via Scikit-Learn Pipelines.
4. **Modellering:** Jämförelse mellan Linjär Regression, Decision Tree och Random Forest.

## 🏆 Resultat
Efter utvärdering med Cross-Validation valdes **Random Forest Regressor** som den slutgiltiga modellen då den uppvisade lägst felmarginal.

| Modell | RMSE (Cross-Val) |
| :--- | :--- |
| Linear Regression | ~69,500 |
| Decision Tree | ~71,000 |
| **Random Forest** | **~50,000** |

**Slutgiltig prestanda på testdata:**
* **MAE (Mean Absolute Error):** ca 32,500 USD
* **RMSE (Root Mean Squared Error):** ca 48,900 USD

## 💡 Rekommendation och Risker
* **Rekommendation:** Modellen presterar tillräckligt bra för att användas som ett första gallringsverktyg för att identifiera intressanta investeringsområden.
* **Risker:** Modellen tenderar att underskatta mycket dyra områden (över 500k USD) på grund av "capping" i ursprungsdatan. Marknaden kan även ha förändrats sedan datan samlades in, vilket kräver löpande omträning med färsk data.