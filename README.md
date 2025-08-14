# Rockburst Intensity Prediction - Visualization Dashboard

A comprehensive React.js web application for visualizing rockburst intensity prediction model results and evaluation metrics.

## 🎯 Overview

This dashboard provides an interactive visualization of a multi-branch neural network model designed to predict rockburst intensity levels in mining operations. The model analyzes seismic, mechanical, and geological features to classify rockburst events into four intensity levels.

## 🚀 Features

### 📊 Model Performance Visualization
- **Cross-validation results** with 5-fold stratified validation
- **Accuracy and loss trends** across different folds
- **Performance metrics** including precision, recall, and F1-score
- **Confusion matrix** visualization

### 📈 Data Distribution Analysis
- **Class distribution** pie chart showing intensity level balance
- **Feature groups distribution** across seismic, mechanical, and geological categories
- **Dataset statistics** and sample counts

### 🔍 Feature Analysis
- **Top feature correlations** with target variable
- **Removed features** due to high correlation (>0.9)
- **Feature importance** rankings
- **Feature group breakdown**

### 🏗️ Model Architecture
- **Multi-branch neural network** visualization
- **Layer-by-layer breakdown** of each branch
- **Fusion layer** architecture
- **Model parameters** and regularization details

### 📋 Evaluation Metrics
- **Detailed classification metrics** for each intensity level
- **Per-class performance** analysis
- **Confusion matrix** with color coding
- **Performance insights** and recommendations

## 🛠️ Technology Stack

- **Frontend**: React.js 19.1.1
- **UI Framework**: Material-UI (MUI) 7.3.1
- **Charts**: Recharts 3.1.2
- **Icons**: Material Icons
- **Styling**: Emotion (CSS-in-JS)

## 📦 Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd rockburst-visualization
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm start
   ```

4. **Open your browser** and navigate to `http://localhost:3000`

## 🎨 Dashboard Sections

### 1. Model Performance
- Cross-validation accuracy by fold
- Validation loss trends
- Overall model performance metrics

### 2. Data Distribution
- Class distribution (4 intensity levels)
- Feature groups breakdown
- Dataset balance analysis

### 3. Feature Analysis
- Top correlated features
- Removed high-correlation features
- Feature importance rankings

### 4. Cross-Validation Results
- Detailed fold-by-fold results
- Performance consistency analysis
- Statistical summaries

### 5. Model Architecture
- Multi-branch neural network structure
- Layer configurations
- Parameter counts and regularization

### 6. Evaluation Metrics
- Confusion matrix
- Per-class precision, recall, F1-score
- Performance insights and recommendations

## 📊 Model Results Summary

### Performance Metrics
- **Overall Accuracy**: 81.77% ± 0.95%
- **Validation Loss**: 0.7593 ± 0.0316
- **Cross-validation**: 5-fold stratified

### Dataset Information
- **Total Samples**: 3,000
- **Intensity Levels**: 4 (0-3)
- **Feature Groups**: 
  - Seismic: 20 features
  - Mechanical: 6 features
  - Geological: 37 features
- **Total Features**: 63 (after feature selection)

### Class Distribution
- **Level 0 (Low)**: 25.3% (758 samples)
- **Level 1 (Medium)**: 25.5% (766 samples)
- **Level 2 (High)**: 24.3% (729 samples)
- **Level 3 (Very High)**: 24.9% (747 samples)

## 🔧 Model Architecture

### Multi-Branch Neural Network
The model uses a sophisticated architecture with three separate branches:

1. **Seismic Branch** (20 features)
   - Dense layers with ReLU activation
   - Batch normalization and dropout regularization
   - Processes seismic and vibration data

2. **Mechanical Branch** (6 features)
   - Handles rock properties and stress data
   - Optimized for mechanical characteristics

3. **Geological Branch** (37 features)
   - Processes location and geological data
   - Includes temporal and spatial features

4. **Fusion Layer**
   - Combines all branch outputs
   - Final classification layer with softmax activation

## 📈 Key Insights

### Strengths
- High precision for extreme cases (Level 0: 94.9%, Level 3: 93.5%)
- Balanced performance across all intensity levels
- Consistent cross-validation results
- Effective feature selection process

### Areas for Improvement
- Some confusion between adjacent intensity levels
- Level 1 and Level 2 have slightly lower precision
- Could benefit from more training data for edge cases

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Static Hosting
The build folder can be deployed to any static hosting service:
- Netlify
- Vercel
- GitHub Pages
- AWS S3

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For questions or support, please open an issue in the repository or contact the development team.

---

**Note**: This dashboard visualizes results from a machine learning model trained on rockburst prediction data. The model achieved 81.77% accuracy using a multi-branch neural network architecture with comprehensive feature engineering and regularization techniques.
