# Legal Document Processor - AI-Powered Document Classification System

![Java](https://img.shields.io/badge/Java-17%2B-blue)
![Swing](https://img.shields.io/badge/GUI-Swing-orange)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-AI%20Services-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Production%20Ready-success)

An intelligent Java application that uses AI to classify, extract text, and summarize legal documents. Features a modern UI, credit-based processing system, and Google Cloud AI integration.

## Features

### **Core Features**
- **AI Document Classification**: Automatically classifies legal documents (contracts, agreements, court filings)
- **Text Extraction**: Extracts text from PDF, DOCX, DOC, and image formats (PNG, JPG, TIFF, BMP)
- **Smart Summarization**: Generates concise summaries using Google Cloud AI
- **Credit System**: Usage-based credit system with transaction tracking
- **Admin Panel**: Comprehensive user and system management
- **Modern UI**: Professional interface with drag & drop support

### **Technical Features**
- **Google Cloud Integration**: Vision AI, Document AI, and Generative AI
- **SQLite Database**: Local storage for document metadata and user data
- **OAuth Authentication**: Secure Google OAuth 2.0 authentication
- **Batch Processing**: Process multiple documents simultaneously
- **File Management**: Organized storage with search capabilities
- **Export Functionality**: Save extracted text and summaries

## Quick Start

### Prerequisites
- **Java 17+** ([Download](https://adoptium.net/))
- **Google Cloud Account** (for full AI features)
- **Maven 3.6+** (for building from source)

### Installation

#### Option 1: Download Pre-built Package
1. Download the latest release from [Releases](https://github.com/yourusername/legal-document-processor/releases)
2. Extract the ZIP file
3. Run `launch-windows.bat` (Windows) or `./launch-linux.sh` (Linux/Mac)

#### Option 2: Build from Source
```bash
# Clone the repository
git clone https://github.com/yourusername/legal-document-processor.git
cd legal-document-processor

# Build the project
mvn clean package

# Run the application
java -jar target/LegalDocumentProcessor.jar
```

### Google Cloud Setup (Optional)
1. Enable Google Cloud APIs:
   - Cloud Vision API
   - Document AI API
   - Generative Language API
2. Download `credentials.json` from Google Cloud Console
3. Place in: `config/credentials.json`

## Usage Guide

###**Main Interface**
The application features four main pages:

1. **Dashboard**: Upload and process documents
2. **Database**: View and manage processed documents
3. **Storage**: Manage stored files (inputs, extracted text, summaries)
4. **Settings**: Configure application preferences

###**Processing Documents**
1. **Upload**: Click "Upload" or drag & drop files/folders
2. **Process**: Click "Run" to analyze the document
3. **View Results**: See extracted text and AI-generated summary
4. **Save**: Click "Save Summary" to store results

###**User Accounts**
- **Sign In**: Click profile button → "Sign in" (Google OAuth)
- **Get Credits**: Click "Get Free Credits" for initial 100 credits
- **View History**: Right-click credit balance → "View Credit History"

###**Admin Features**
- **Admin Login**: Right-click profile button → "Admin Login"
- **Default Admin**: `admin@legalai.com` / `admin123`
- **Admin Panel**: Manage users, credits, and system statistics

##Project Structure

```
legal-document-processor/
├── src/main/java/org/example/
│   ├── ui/                    # User Interface
│   │   ├── MainWindowUI.java  # Main application window
│   │   ├── AppLauncher.java   # Application entry point
│   │   └── components/        # UI components
│   ├── auth/                  # Authentication
│   │   ├── AuthManager.java   # Google OAuth management
│   │   └── TokenManager.java  # Token handling
│   ├── storage/               # Data storage
│   │   ├── StorageManager.java # Database operations
│   │   └── CreditService.java # Credit system
│   ├── core/                  # Core processing
│   │   └── SummarizationBridgeRest.java # AI processing
│   └── ui/theme/              # UI theming
├── src/main/resources/
│   ├── Icons/                 # Application icons
│   └── config/                # Configuration templates
├── target/                    # Build output
├── dist/                      # Distribution package
└── pom.xml                    # Maven configuration
```

##Configuration

### Database Configuration
The application automatically creates a SQLite database (`legal_documents.db`) with the following tables:
- `documents`: Document metadata and processing results
- `users`: User information and credit balances
- `credit_transactions`: Credit transaction history
- `admin_users`: Admin user accounts

### Credit System
- **Initial Credits**: 100 free credits on first sign-in
- **Credit Usage**: Approximately 10 credits per document processed
- **Transaction Log**: All credit transactions are recorded
- **Admin Controls**: Admins can add/remove credits for users

##Advanced Features

### Drag & Drop Support
- **Files**: Drop individual files onto the application
- **Folders**: Drop entire folders (processes all supported files)
- **Multiple Files**: Drop multiple files for batch processing

### Batch Processing
1. Click "Batch" button or drag multiple files
2. Select processing options (upload only or full processing)
3. Monitor progress in status bar
4. View batch report upon completion

### Storage Management
- **Inputs**: Original uploaded files
- **Extracted**: Text extraction results
- **Summaries**: AI-generated summaries
- **Search**: Full-text search across all storage

##Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| "Java not found" | Install Java 17+ and add to PATH |
| "Google Cloud authentication failed" | Check `credentials.json` path and permissions |
| "Insufficient credits" | Click "Get Free Credits" or contact admin |
| "Database error" | Delete `legal_documents.db` to reset |
| "UI looks different" | This is normal - some Java version warnings don't affect functionality |

### Log Files
Check the following locations for logs:
- Application logs: Output to console
- Google OAuth tokens: `tokens/` directory
- Database file: `legal_documents.db`

##Testing

### Test Scenarios
1. **Single Document Processing**: Upload and process a PDF file
2. **Batch Processing**: Process multiple documents simultaneously
3. **Credit System**: Test credit deduction and history
4. **Admin Features**: Verify user management capabilities
5. **Error Handling**: Test with unsupported file formats

### Test Files
Sample test documents are available in `test-documents/` directory.

##Performance

- **Processing Time**: ~10-30 seconds per document (depending on size)
- **Memory Usage**: 1-2GB RAM recommended
- **Storage**: Minimal (~10MB for application, plus document storage)

##Contributing

### Development Setup
```bash
# 1. Fork the repository
# 2. Clone your fork
git clone https://github.com/yourusername/legal-document-processor.git

# 3. Create a feature branch
git checkout -b feature/amazing-feature

# 4. Make your changes and commit
git commit -m 'Add amazing feature'

# 5. Push to your fork
git push origin feature/amazing-feature

# 6. Create a Pull Request
```

### Code Style
- Follow Java naming conventions
- Use meaningful variable and method names
- Add Javadoc comments for public methods
- Maintain consistent indentation (4 spaces)

##License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

##Acknowledgments

- **Google Cloud Platform** for AI services
- **FlatLaf** for modern Swing look and feel
- **SQLite** for lightweight database
- **Apache PDFBox & POI** for document processing

##Support

For support, please:
1. Check the [Troubleshooting](#troubleshooting) section
2. Search existing [Issues](https://github.com/yourusername/legal-document-processor/issues)
3. Create a new issue with detailed error information

##Roadmap

- [ ] **v1.1**: Multi-language support
- [ ] **v1.2**: Cloud synchronization
- [ ] **v1.3**: Mobile companion app
- [ ] **v1.4**: Advanced analytics dashboard

---

**Built with ❤️ for the legal community** | [View on GitHub](https://github.com/yourusername/legal-document-processor) | [Report Bug](https://github.com/yourusername/legal-document-processor/issues)
