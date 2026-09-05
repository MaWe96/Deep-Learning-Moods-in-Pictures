# Deep-Learning-Moods-in-Pictures

Detta projekt implementerar en djupinlärningsmodell (CNN) för att klassificera mänskliga ansiktsuttryck baserat på datasetet **FER-2013**. Projektet fokuserar på att gå från en enkel baslinjemodell till en optimerad arkitektur genom att hantera utmaningar som klassobalans, overfitting och begränsad datamängd.

## Teknisk arkitektur
*   **Modell:** Convolutional Neural Network (CNN) byggt med TensorFlow/Keras.
*   **Data Augmentation:** Inbyggda lager för slumpmässig rotation, zoom och horisontell spegling för att öka modellens generaliseringsförmåga.
*   **Balansering:** Strategisk hantering av klassobalans (särskilt för klassen *disgust*) genom `Class Weights`.
*   **Regularisering:** Användning av `Dropout` (0.5) och `EarlyStopping` för att effektivt motverka överträning.
*   **Analys:** Fördjupad utvärdering via Confusion Matrix och Classification Report (Precision, Recall och F1-score).

## Experiment och Resultat
Vi genomförde två huvudsakliga körningar för att mäta effekten av datamängd och optimeringstekniker.

| Experiment | Träningsbilder | Tekniker (Augmentation/Weights/Dropout) | Test Accuracy |
| :--- | :--- | :--- | :--- |
| **X_small** | 560 bilder | ❌ Ej applicerat | 22.9% |
| **X_large (Opt)** | 9 948 bilder | ✅ Aktiverat | **48.0%** |

### Inlärningskurvor
Modellen tränades över 50 epoker med `EarlyStopping` aktiverat för att återställa de bästa vikterna och förhindra att modellen memorerar brus i träningsdatan.

![Inlärningskurvor](plots/plots.png)
*Figur 1: Träningshistorik för Accuracy och Loss.*

### Felanalys (Confusion Matrix)
Genom att analysera felmatrisen ser vi modellens styrkor och svagheter. Den är särskilt träffsäker på "Happy" och "Surprise", medan de visuella likheterna mellan "Neutral" och "Sad" utgör den största utmaningen.

![Confusion Matrix](plots/heatmap.png)
*Figur 2: Heatmap som visar modellens prediktioner kontra de faktiska klasserna.*

## Teknisk Reflektion
En av de största utmaningarna i projektet var hanteringen av underrepresenterade klasser. Klassen "disgust" har bara 348 träningsbilder jämfört med 1 600 för övriga klasser, så `Class Weights` användes proaktivt för att förhindra att modellen ignorerar den. Confusion matrix visar att detta fungerat: modellen når en recall på 0.66 för "disgust", trots att den är den minsta klassen.

Införandet av `Data Augmentation` och `Dropout` visade sig också vara kritiskt. Dessa tekniker minskade gapet mellan träning och validering avsevärt, vilket tyder på att modellen lärt sig mer robusta särdrag istället för att bara memorera träningsbilderna.

## Installation
1. Klona repot:
```bash
git clone https://github.com/DITT-ANVÄNDARNAMN/DITT-REPOT-NAMN.git
```
2. Installera nödvändiga bibliotek:
```bash
pip install -r requirements.txt
```
3. Kör notebooken