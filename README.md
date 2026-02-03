# The Hollywood AI Pivot (2023-2025): Rhetoric vs. Reality

A strategic analysis of AI adoption across major media conglomerates using SEC filings, earnings transcripts, and NLP/sentiment analysis.

## Overview

This project quantifies the gap between corporate AI optimism (executive sentiment) and material strategic actions (8-K filings) for **Disney, Netflix, Paramount, and Warner Bros. Discovery** from 2023-2025.

**Key Finding**: A significant surge in AI optimism in late 2025 has yet to be matched by material 8-K strategic events—a 6-9 month execution lag.

## Key Findings

- **The Execution Gap**: Executive sentiment peaks in late 2025, but 8-K filings lag by 6-9 months
- **Strategic Bifurcation**: Netflix leads "Expansion" activities; legacy studios focus on "Risk Mitigation" and "Alignment"
- **The Sora Effect**: OpenAI's Sora (2024) catalyzed executive sentiment shifts
- **Defensive vs. Offensive**: 2023 AI activity was purely defensive (post-strike); 2025 reached "Strategic Alignment" phase

## Data & Methodology

### Data Sources
- **10-K/10-Q Filings**: Annual and quarterly regulatory disclosures from SEC EDGAR
- **Earnings Transcripts**: Quarterly earnings call transcripts (2023-2025)
- **8-K Filings**: Material event disclosures with AI-related keywords

### NLP Pipeline
1. **Stance Classification**: Rule-based logic + Word Embeddings → positioning (Adoption/Exploration/Neutral/Risk)
2. **Sentiment Analysis**: FinBERT → financial tone confidence scores
3. **Strategic Classification**: LLM-based (NotebookLM) → 8-K categorization (Adoption/Risk/Alignment)
4. **Data Integration**: SQL joins to unify sentiment scores, 8-K event counts, and external milestones into cohesive time-series dataset
5. **Visualization**: Dual-axis Tableau dashboard (Sentiment vs. 8-K Events)

## Files & Notebooks

- **`01_SEC_Financial_Cleaning.ipynb`** - SEC filing extraction, HTML/text parsing, and financial sentiment analysis
- **`02_Earnings_Call_Transcrip_Cleaning.ipynb`** - Earnings transcript cleaning, sentiment pipeline, and strategic classification
- **`03_data structure.ipynb`** - Data integration, SQL joins, and time-series dataset creation
- **`hollywood_ai_pivot/`** - Tableau visualization dashboard (interactive)
- **`README.md`** - This file

## Quick Start

### Prerequisites
```bash
pip install pandas numpy scikit-learn transformers tableau-api-lib
```

### Running the Pipeline
1. **Data Collection**: Execute `01_SEC_Financial_Cleaning.ipynb` and `02_Earnings_Call_Transcrip_Cleaning` to extract and process SEC filings
2. **Sentiment Analysis**: Run `03_data structure.ipynb` for transcript analysis and classification
3. **Visualization**: Open the Tableau dashboard at: https://public.tableau.com/views/hollywood_ai_pivot/HollywoodAIPivot2023-2025

## Key Quotes from Executives

> *"AI developments represent interesting opportunities for us, but also substantial disruption."*  
— Disney Leadership, 2023 Q2 (during SAG-AFTRA strikes)

> *"Generative AI has tremendous potential for our recommendations and discovery systems."*  
— Netflix Leadership, 2024 Q2

> *"VFX sequences completed 10x faster using AI-powered tools vs. traditional workflows."*  
— Netflix Leadership, 2025 Q2

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Data Collection | Python, SEC EDGAR API |
| NLP | FinBERT, Word2Vec, NotebookLM |
| Data Processing | Pandas, NumPy |
| Data Integration | SQL (joins across sentiment scores, event counts, external milestones) |
| Visualization | Tableau Public |

## Author
[GitHub](https://github.com/XinranStat)

## License

This project is open source for educational and research purposes.

---

**Last Updated**: February 2, 2026
