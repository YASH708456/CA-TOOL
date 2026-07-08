# CA Tool - Setup Guide

## Overview
CA Tool is an AI-powered Balance Sheet Generator for CA professionals using ICAI format.

## Features
✅ Manual data entry for Balance Sheet
✅ Excel file upload support
✅ ICAI format compliance
✅ PDF export
✅ Excel export
✅ Real-time balance validation
✅ Responsive web interface

## Tech Stack
- **Frontend:** React.js, Axios
- **Backend:** Python Flask, CORS
- **Export:** OpenPyXL (Excel), ReportLab (PDF)
- **Database:** Optional (currently file-based)

## Prerequisites
- Node.js (v14+)
- Python (v3.8+)
- npm or yarn

## Installation

### Backend Setup
```bash
# Install Python dependencies
pip install -r requirements.txt

# Run Flask server
python app.py
```
The backend will run on `http://localhost:5000`

### Frontend Setup
```bash
# Install Node dependencies
npm install

# Start React development server
npm start
```
The frontend will run on `http://localhost:3000`

## Usage

1. Open `http://localhost:3000` in your browser
2. Enter Company Name and As on Date
3. Fill in financial data:
   - Equity & Liabilities
   - Assets
4. System validates balance automatically
5. Generate and export Balance Sheet

## Folder Structure
```
CA-TOOL/
├── src/
│   ├── components/
│   │   ├── BalanceSheetForm.js
│   │   ├── BalanceSheetForm.css
│   │   ├── BalanceSheetPreview.js
│   │   └── BalanceSheetPreview.css
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── public/
│   └── index.html
├── app.py
├── requirements.txt
├── package.json
└── README.md
```

## API Endpoints

### Generate Balance Sheet
**POST** `/api/generate-balance-sheet`

Request:
```json
{
  "company_name": "ABC Corporation",
  "as_on_date": "2024-03-31",
  "equity_liabilities": {...},
  "assets": {...}
}
```

Response: Excel file download

### Validate Balance Sheet
**POST** `/api/validate-balance-sheet`

Response:
```json
{
  "is_balanced": true,
  "equity_total": 1000000,
  "assets_total": 1000000,
  "difference": 0
}
```

## Future Enhancements
- Project Feasibility Report generation
- CMA (Cost & Management Accounting) reports
- Multi-file upload support
- Database integration
- User authentication
- Report templates customization
- AI-powered insights

## Support
For issues or questions, create an issue on GitHub.

## License
MIT License - Feel free to use and modify
