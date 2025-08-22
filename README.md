# 📄 Form Auto-Verify with OCR.space

A modern web application for automated form verification using advanced OCR technology. Upload documents, extract data automatically, and verify form submissions with high accuracy.

![OCR Processing](src/assets/ocr-hero.jpg)

## 🌟 Features

- **🚀 Advanced OCR**: Powered by OCR.space API with 95%+ accuracy
- **📊 Smart Field Extraction**: Automatically detects emails, phones, addresses, names
- **🔍 Document Analysis**: Supports ID cards, forms, certificates, invoices
- **✅ Data Verification**: Compare extracted vs. submitted data with confidence scores
- **🌐 Multi-language**: Support for 24+ languages including Arabic, Chinese, Japanese
- **📱 Responsive UI**: Modern React frontend with Tailwind CSS
- **⚡ Fast Processing**: 2-4 second OCR processing with cloud-based API

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for lightning-fast development
- **Tailwind CSS** for modern styling
- **Shadcn/UI** components
- **Lucide React** icons

### Backend
- **Node.js** with Express.js
- **OCR.space API** for text extraction
- **Sharp** for image processing
- **Multer** for file uploads
- **Joi** for validation

## 🚦 Quick Start

### Prerequisites
- Node.js 18+
- OCR.space API key (get free at [ocr.space](https://ocr.space/OCRAPI))

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/form-auto-verify-ocr.git
cd form-auto-verify-ocr

# Install frontend dependencies
npm install

# Install backend dependencies
cd backend
npm install

# Setup environment variables
cp .env.example .env
# Edit .env and add your OCR.space API key
```

### Configuration

Create `backend/.env` with your settings:

```env
# OCR Configuration
OCR_SPACE_API_KEY=your_ocr_space_api_key_here
OCR_TIMEOUT=30000

# Server Configuration
PORT=3001
NODE_ENV=development
FRONTEND_URL=http://localhost:8080
```

### Running the Application

```bash
# Start backend (from backend directory)
npm start

# Start frontend (from root directory)
npm run dev
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

## 📖 Usage

1. **Upload Document**: Drag & drop or select an image file (JPG, PNG)
2. **OCR Processing**: Watch as text is extracted using OCR.space
3. **Review Results**: See extracted fields with confidence scores
4. **Fill Form**: Use auto-populated form fields
5. **Verify Data**: Compare extracted vs. submitted data for accuracy

## 🔗 API Endpoints

### POST `/api/ocr/process`
Process uploaded document with OCR

```javascript
// Request
FormData: {
  document: File,      // Image file
  language: 'eng',     // Language code
  enhanceImage: true   // Enable preprocessing
}

// Response
{
  "success": true,
  "data": {
    "extractedData": {...},
    "ocrConfidence": 0.95,
    "processingTime": 1250
  }
}
```

### POST `/api/ocr/verify`
Verify extracted data against form submission

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
npm test
```

## 📦 Deployment

See [DEPLOY.md](DEPLOY.md) for deployment instructions on Vercel, Heroku, and other platforms.

## 🔄 Migration from Tesseract.js

This project has been upgraded from Tesseract.js to OCR.space API for better performance. See [backend/OCR_SPACE_REFACTORING_README.md](backend/OCR_SPACE_REFACTORING_README.md) for migration details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [OCR.space](https://ocr.space/) for the powerful OCR API
- [Shadcn/UI](https://ui.shadcn.com/) for beautiful React components
- [Tailwind CSS](https://tailwindcss.com/) for utility-first styling

## 📈 Performance

- **OCR Processing**: 2-4 seconds average
- **Accuracy**: 95%+ for clear documents
- **Languages**: 24+ supported
- **File Support**: JPG, PNG up to 10MB

---

**Built with ❤️ by Akshat Raikhere**
