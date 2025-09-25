# TikTok Verified Status Prediction Project

## 📊 Project Overview

This project analyzes TikTok video data to predict verified status using machine learning techniques. The analysis focuses on identifying key factors that distinguish verified accounts from non-verified accounts on TikTok, helping understand the characteristics of verified content creators.

## 🎯 Objectives

- Analyze TikTok video data to understand verified account patterns
- Build a predictive model to identify verified status
- Identify key features that influence verification likelihood
- Provide insights into verified account characteristics

## 📈 Key Findings

- **Model Performance**: 67% accuracy with 74% precision for verified accounts
- **Class Balance**: Implemented upsampling to address class imbalance
- **Key Predictors**: Video engagement metrics and content characteristics
- **Data Quality**: 19,382 videos with comprehensive feature set

## 🛠️ Technical Approach

### Data Preprocessing
- Removed missing values and duplicates
- Implemented upsampling to balance verified vs non-verified classes
- Created text length feature from video transcriptions
- Handled categorical variables with one-hot encoding

### Feature Engineering
- **Text Analysis**: Extracted video transcription text length
- **Engagement Metrics**: Video views, likes, shares, downloads, comments
- **Content Features**: Video duration, claim status, author ban status
- **Categorical Encoding**: One-hot encoding for claim_status and author_ban_status

### Model Development
- **Algorithm**: Logistic Regression with max_iter=800
- **Train/Test Split**: 75/25 split with random state for reproducibility
- **Class Balancing**: Upsampling of minority class (verified accounts)
- **Evaluation**: Comprehensive metrics including precision, recall, F1-score

## 📊 Results

### Model Performance Metrics
- **Accuracy**: 67%
- **Precision (Verified)**: 74%
- **Recall (Verified)**: 52%
- **F1-Score (Verified)**: 61%
- **Precision (Not Verified)**: 63%
- **Recall (Not Verified)**: 82%
- **F1-Score (Not Verified)**: 71%

### Key Insights
- **Verified accounts** show distinct engagement patterns
- **Video engagement metrics** are strong predictors of verification
- **Content characteristics** (claim status, ban status) influence verification
- **Text length** provides additional predictive signal

### Feature Importance
- **Video engagement metrics** (views, likes, shares, downloads, comments)
- **Content characteristics** (claim status, author ban status)
- **Video duration** and **text length**

## 📁 Project Structure

```
tiktok-verified-status-prediction/
├── tiktok_data_analysis_project.ipynb  # Main analysis notebook
├── README.md                           # Project documentation
├── requirements.txt                    # Python dependencies
└── .gitignore                         # Git ignore file
```

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required Python packages (see requirements.txt)

### Installation
1. Clone this repository
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset: `tiktok_dataset.csv`
4. Open and run the Jupyter notebook

### Usage
1. Place the CSV data file in the same directory as the notebook
2. Run all cells in the notebook sequentially
3. The model will be trained and evaluated automatically

## 📊 Data Description

The dataset contains 19,382 TikTok videos with the following key features:
- **Video Information**: Duration, transcription text, video ID
- **Engagement Metrics**: View count, like count, share count, download count, comment count
- **Content Characteristics**: Claim status, author ban status
- **Target Variable**: Verified status (verified/not verified)

## 🔍 Analysis Highlights

### Data Quality
- 298 missing values in claim_status and video_transcription_text
- No missing values in engagement metrics
- Class imbalance addressed through upsampling

### Feature Relationships
- Strong correlation between engagement metrics
- Text length shows moderate correlation with verification
- Content characteristics provide predictive signal

### Model Validation
- Confusion matrix shows balanced performance across classes
- Feature importance analysis reveals key predictors
- Model handles class imbalance effectively

## 📈 Visualizations

The notebook includes comprehensive visualizations:
- Box plots for outlier detection in engagement metrics
- Histogram of text length distribution by verification status
- Correlation heatmap for feature relationships
- Confusion matrix for model performance assessment

## 🎯 Business Implications

### Verification Insights
1. **Engagement Quality**: High engagement metrics correlate with verification
2. **Content Authenticity**: Claim status and ban status are important factors
3. **Content Length**: Text length provides additional verification signal
4. **Creator Behavior**: Verified accounts show distinct content patterns

### Model Applications
- **Content Moderation**: Identify potentially verifiable accounts
- **Creator Support**: Guide content creators toward verification
- **Platform Analytics**: Understand verification criteria patterns

## 🔧 Model Improvements

### Potential Enhancements
1. **Feature Engineering**: Additional text analysis features
2. **Advanced Models**: Random Forest or Gradient Boosting
3. **Text Processing**: TF-IDF or word embeddings for transcription text
4. **Temporal Features**: Time-based engagement patterns

## 📊 Data Insights

### Verified Account Characteristics
- Higher average engagement across all metrics
- Longer video transcription text
- Different claim status distribution
- Lower author ban status rates

### Content Patterns
- Verified accounts produce more engaging content
- Text length correlates with verification likelihood
- Engagement metrics show strong predictive power

## 🤝 Contributing

This project was developed as part of a data analysis course. Feel free to:
- Fork the repository
- Submit issues or suggestions
- Create pull requests for improvements

## 📄 License

This project is for educational purposes. Please ensure you have proper permissions for any commercial use of the data or code.

## 👨‍💻 Author

Developed as part of the TikTok verified status prediction analysis project.

---

*For questions or feedback, please open an issue in this repository.*
