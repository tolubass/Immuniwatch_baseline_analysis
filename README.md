# Immuniwatch Baseline Sentiment Analysis

Public perception analysis of immunization across Nigerian social media platforms using sentiment analysis and natural language processing.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Findings](#-key-findings)
- [Project Structure](#-project-structure)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Usage](#-usage)
- [Main Recommendations](#-main-recommendations)
- [Contributors](#-contributors)
- [Contact](#-contact)

---

## 📋 Overview

This project presents a comprehensive baseline sentiment analysis of vaccine-related conversations on Nigerian social media platforms. Over **45,000 posts** were collected and analyzed from Facebook, Twitter/X, Instagram, TikTok, and blogs spanning 2008-2025.

### Objectives

- Determine overall sentiment distribution (positive, neutral, negative) toward vaccines
- Identify key topics and themes driving vaccine conversations
- Examine geographic variations in vaccine sentiment within Nigeria
- Detect misinformation-related cues and distrust indicators
- Establish temporal patterns in vaccine discourse

---

## 🎯 Key Findings

- **Positive Sentiment**: 56.6% (17,756 posts)
- **Negative Sentiment**: 40.3% (12,644 posts)
- **Neutral Sentiment**: 3.5% (1,103 posts)

**Geographic Focus**: Analysis concentrated in Minna (Niger) and Ikeja (Lagos), accounting for >95% of tagged posts.

**Platform Distribution**: Facebook (60%) and Twitter/X (39%) dominate vaccine discourse.

**Emotional Landscape**: Neutral tone (51.2%), Joy (10.2%), Sadness (8.0%), Anger (7.1%)

---

## 📁 Project Structure

```
Immuniwatch_baseline_analysis/
│
├── data/                                  # Dataset files
│   ├── clean_scraped_posts.csv           # Cleaned dataset
│   ├── merged_vaccines_data.csv          # Merged data
│   └── preprocessed_final.csv            # Final preprocessed data
│
├── notebooks/                             # Jupyter notebooks
│   ├── EDA_exploration.ipynb             # Exploratory data analysis
│   ├── data_cleaning_and_preprocessing.ipynb
│   ├── data_inspection.ipynb             # Initial data inspection
│   ├── sentiment_baseline_model.ipynb    # Sentiment analysis model
│   └── social_media_vaccine_data_merge.ipynb
│
├── output/                                # Visualizations and results
│   ├── Immuniwatch workflow.docx         # Project workflow document
│   ├── emotion_distribution.png
│   ├── sentiment_distribution.png
│   ├── wordcloud_negative_fig.png
│   ├── wordcloud_neutral_fig.png
│   ├── wordcloud_positive_fig.png
│   ├── location_top20.png
│   ├── top20_hashtags.png
│   └── [30+ other visualization files]
│
├── sample_for_manual_labeling.csv        # Validation dataset (100 samples)
└── README.md                              # Project documentation
```

---

## 📊 Dataset

### Data Sources
- Twitter/X, Facebook, Instagram, TikTok, and Blogs
- **Total Posts**: 45,005 (cleaned from 47,000+)
- **Time Period**: 2008-2025 (80% from 2024-2025)
- **Languages**: English (80%), Igbo (6%), French (2%)

### Search Keywords
*vaccine, vaccines, immunization, vaccination, polio, measles, COVID-19, dose, immunize*

---

## 🔬 Methodology

### Sentiment Analysis
**Model**: `lxyuan/distilbert-base-multilingual-cased-sentiments-student`
- Multilingual capabilities (English, Nigerian languages, French)
- Three-category output (Positive, Negative, Neutral)
- **Validation**: 67% accuracy, F1 Score: 0.67

### Emotion Detection
**Model**: `j-hartmann/emotion-english-distilroberta-base`
- Identifies seven emotions: joy, sadness, anger, fear, surprise, disgust, neutral

### Analysis Pipeline
1. **Data Collection**: Social media scraping using APIs and web scraping tools
2. **Data Cleaning**: Removed duplicates, standardized timestamps, cleaned text
3. **Exploratory Analysis**: Summary statistics, engagement patterns, temporal trends
4. **Sentiment Classification**: Applied transformer-based models
5. **Visualization**: Generated 30+ charts and word clouds

---

## 💻 Usage

All analysis was performed using Jupyter Notebooks. To explore the analysis:

```bash
# Navigate to notebooks directory
cd notebooks/

# Launch Jupyter Notebook
jupyter notebook
```

### Notebook Workflow
1. **data_inspection.ipynb** - Initial data exploration
2. **data_cleaning_and_preprocessing.ipynb** - Data preparation
3. **social_media_vaccine_data_merge.ipynb** - Merge multiple data sources
4. **EDA_exploration.ipynb** - Exploratory data analysis
5. **sentiment_baseline_model.ipynb** - Sentiment analysis and modeling

---

## 📈 Main Recommendations

1. **Trust-Building**: Partner with community leaders and local healthcare providers
2. **Targeted Messaging**: Develop geographically specific campaigns
3. **Empathetic Communication**: Address safety fears with evidence
4. **Amplify Positive Voices**: Support pro-vaccine advocates
5. **Rapid Response**: Monitor and counter misinformation quickly

---

## 👥 Contributors

- **AHFIDAILabs** - AI & Social Informatics Team
- **tolubass** - Tolulope Olowolaju

---

## 📞 Contact

For questions or collaborations:
- **GitHub**: [@AHFIDAILabs](https://github.com/AHFIDAILabs)
- **Issues**: [Report an issue](https://github.com/AHFIDAILabs/Immuniwatch_baseline_analysis/issues)

---

**Last Updated**: December 2025
