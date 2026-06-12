# APT-Chatbot (Axrail Document Chatbot)

## 📋 Project Overview

The **APT-Chatbot** is an intelligent document search chatbot built for the Axrail platform. It provides a user-friendly interface for employees to quickly find and access internal Axrail documents through natural language queries. The chatbot is powered by AWS services and delivers fast, accurate document retrieval.

---

## 🎯 Key Features

- **💬 Conversational Interface** - Clean, intuitive chat UI built with HTML5
- **🔍 Document Search** - Find internal Axrail documents with natural language queries
- **📱 Responsive Design** - Teal-themed interface optimized for desktop and mobile
- **⚡ Real-time Results** - Instant document retrieval and display
- **🔗 Quick Access** - Direct links to documents
- **✨ Smart Formatting** - Automatic text cleaning and bullet-point formatting

---

## 🏗️ Architecture

### Frontend
- **Technology**: HTML5, CSS3, Vanilla JavaScript
- **Framework**: Single-page application (SPA)
- **Styling**: Custom CSS with gradient backgrounds and smooth animations
- **File**: `Axrail Document Chatbot.html`

### Backend (AWS Services)
- **API Gateway**: REST endpoint at `https://95iionk9s5.execute-api.us-east-1.amazonaws.com/get-doc`
- **Region**: `us-east-1`
- **Lambda Functions**: Handles document search queries
- **Database**: Document storage and indexing (likely DynamoDB or similar)
- **Hosting**: AWS Amplify (`main.d3awdnr7zmepgq.amplifyapp.com`)

---

## 📦 AWS Services Used

| Service | Purpose |
|---------|---------|
| **API Gateway** | REST endpoint for chatbot queries |
| **Lambda** | Backend logic for document search |
| **DynamoDB/S3** | Document storage and indexing |
| **Amplify** | Frontend hosting and deployment |
| **CloudWatch** | Logging and monitoring |

---

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection
- Access to AWS Lambda backend

### Usage

1. **Open the Chatbot**
   - Access the HTML file directly or through AWS Amplify hosting
   - The chat interface loads with a greeting message

2. **Ask a Question**
   - Type your query in the input field
   - Examples:
     - `"acceptable use"`
     - `"show all documents"`
     - `"security policies"`
   - Press Enter or click Send

3. **View Results**
   - Bot returns matching documents as cards
   - Each card shows:
     - Document title
     - Document snippet/preview
     - Direct link to the document

---

## 🛠️ Technical Details

### Frontend Components

#### 1. **UI Structure**
- Chat header with branding
- Scrollable message area
- Input field with send button
- Responsive card layout for results

#### 2. **Message Types**
- **User Messages**: Green background, right-aligned
- **Bot Messages**: White background with teal border, left-aligned
- **Result Cards**: Formatted document previews with links

#### 3. **Text Processing**
```javascript
cleanText(raw)
- Normalizes line breaks (CRLF to LF)
- Formats numbered lists
- Converts bullets to new lines
- Removes markdown symbols
- Collapses excess whitespace
```

#### 4. **API Communication**
```javascript
Endpoint: /get-doc
Method: GET
Query Parameter: ?query={user_input}
Response Format: JSON with results array
```

---

## 📊 API Response Format

### Example Request
```
GET https://95iionk9s5.execute-api.us-east-1.amazonaws.com/get-doc?query=acceptable%20use
```

### Expected Response
```json
{
  "results": [
    {
      "title": "Acceptable Use Policy",
      "snippet": "Outlines guidelines for proper use of company resources...",
      "url": "https://docs.example.com/acceptable-use"
    },
    {
      "title": "IT Security Standards",
      "snippet": "Standards for information security and data protection...",
      "url": "https://docs.example.com/it-security"
    }
  ]
}
```

---

## 🎨 UI/UX Features

### Color Scheme
- **Primary**: Teal (#00796b) - Header and buttons
- **Secondary**: Light cyan (#e0f7fa) - Background gradient
- **User Messages**: Green (#c8e6c9)
- **Bot Messages**: White with teal border

### Responsive Design
- Adaptive width (450px base)
- Smooth scrolling
- Mobile-friendly input
- Custom scrollbar styling

### User Experience
- Auto-scroll to latest message
- Clean text formatting
- Clear visual hierarchy
- Instant visual feedback on interactions

---

## 🔌 Event Handling

| Event | Handler |
|-------|---------|
| Click Send Button | `sendQuery()` |
| Press Enter Key | `sendQuery()` |
| User Input | `cleanText()` → Display |
| API Response | Parse → Format → Display |

---

## 🐛 Error Handling

- **Network Error**: Displays "Error connecting to API" message
- **Invalid Response**: Falls back to plain text display
- **Malformed JSON**: Attempts automatic cleanup and display

---

## 📈 Future Enhancements

- [ ] Authentication and user sessions
- [ ] Chat history and bookmarks
- [ ] Advanced filtering options
- [ ] Document preview modal
- [ ] Multi-language support
- [ ] Sentiment analysis
- [ ] User feedback ratings
- [ ] Analytics dashboard

---

## 🔒 Security Considerations

- ✅ Uses HTTPS for API calls
- ✅ Input validation and sanitization
- ✅ XSS protection through `textContent` (not `innerHTML`)
- ✅ CORS configuration on AWS API Gateway
- ⚠️ Ensure AWS credentials are properly managed
- ⚠️ Rate limiting on API Gateway recommended
- ⚠️ User authentication should be implemented for production

---

## 📝 File Structure

```
APT-Chatbot/
├── README.md (this file)
└── Axrail Document Chatbot.html (main application)
```

---

## 🚢 Deployment

### Current Setup
- Hosted on AWS Amplify
- Original URL: `https://main.d3awdnr7zmepgq.amplifyapp.com/`

### Deployment Steps
1. Save the HTML file
2. Deploy to AWS Amplify
3. Configure API Gateway endpoint
4. Test API connectivity
5. Monitor CloudWatch logs

---

## 📞 Support & Maintenance

- **Issue Tracking**: GitHub Issues
- **Backend Support**: AWS Support for Lambda/API Gateway issues
- **Frontend Support**: Standard web browser debugging tools (DevTools)

---

## 📄 License

Please refer to the repository for license information.

---

## 👤 Author

- **Repository**: leowkahheng111-source/APT-Chatbot
- **Created**: September 21, 2025
- **Status**: Active Development

---

## 🔗 Related Resources

- [AWS API Gateway Documentation](https://docs.aws.amazon.com/apigateway/)
- [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/)
- [AWS Lambda](https://docs.aws.amazon.com/lambda/)

---

**Last Updated**: 2026-06-12
