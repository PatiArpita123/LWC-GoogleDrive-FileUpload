# ☁️ Salesforce Google Drive Integration (LWC)

A **Salesforce Lightning Web Components (LWC)** project that integrates **Google Drive with Salesforce Accounts**.

This application allows users to:

- Automatically create **Google Drive folders for Accounts**
- Upload files directly to Google Drive
- View and manage files inside Salesforce
- Move files to trash and restore them
- Permanently delete files
- Generate **Account PDF reports** and store them in Google Drive

---

# 📌 Features

### 📁 Account Folder Management
- Automatically checks if a folder exists for the Account
- Creates a folder in Google Drive if missing
- Each Account gets its own Google Drive folder

---

### 📤 File Upload
- Upload files directly from Salesforce
- Maximum file size: **5 MB**
- Selected file preview before upload
- Upload progress spinner

---

### 📂 File Management

Users can perform the following actions:

- Preview files
- Download files
- Move files to Trash
- Restore files from Trash
- Permanently delete files

---

### 🗑️ Trash Management

A dedicated **Trashed Files section** allows users to:

- View deleted files
- Restore files
- Permanently delete files

---

### 📄 Account Report Generator

Users can generate a **PDF report of Account details**, which includes:

- Account Information
- Related Contacts
- Related Opportunities

The report is automatically:

1. Generated in Salesforce
2. Converted to PDF
3. Uploaded to the Account's Google Drive folder

If a report already exists, users can **replace the existing report**.

---

# 🏗️ Tech Stack

- **Salesforce Lightning Web Components (LWC)**
- **Apex**
- **Google Drive REST API**
- **Salesforce Named Credentials**
- **HTML**
- **CSS**
- **JavaScript**

---

# 📂 Project Structure

```
lwc/
│
├── accountGoogleDrive
│   ├── accountGoogleDrive.html
│   ├── accountGoogleDrive.js
│   ├── accountGoogleDrive.css
│
apex/
│
├── GoogleDriveUpload.cls
├── AccountPdfGenerator.cls
```

---

# ⚙️ Salesforce Features Used

- Lightning Web Components
- Apex Callouts
- Named Credentials
- Custom Labels
- Static Resources
- Lightning Confirm
- Toast Notifications

---

# 🔗 Google Drive API Features Used

The project interacts with **Google Drive API v3** to perform the following operations:

- Create folders
- Upload files
- Retrieve files
- Move files to trash
- Restore files
- Permanently delete files
- Manage permissions

---

# 📄 Account PDF Report

The generated PDF report contains:

### Account Details
- Name
- Industry
- Rating
- Phone
- Website
- Annual Revenue
- Number of Employees
- Billing Address

### Related Contacts
- Name
- Email
- Phone

### Related Opportunities
- Opportunity Name
- Stage
- Amount
- Close Date

The report is automatically formatted using **HTML → PDF conversion in Apex**.

---

# 🚀 How It Works

1. User opens an **Account Record Page**
2. LWC checks if the Account folder exists in Google Drive
3. If not, user can create the folder
4. Files can be uploaded directly from Salesforce
5. Files are displayed in a table
6. Users can preview, download, delete, or restore files
7. Account reports can be generated and stored in the folder

---

# 🔐 Google Drive Setup

To connect Salesforce with Google Drive:

1. Create a **Google Cloud Project**
2. Enable **Google Drive API**
3. Create OAuth credentials
4. Configure **Named Credential** in Salesforce
5. Use Named Credential for Apex callouts

---

# 🖥️ UI Features

- Modern card-based UI
- Responsive design
- File preview icons
- Upload progress indicators
- Clean table layout
- Separate sections for files and trash

---

# 📚 Learning Outcomes

This project demonstrates:

- Salesforce **External API Integration**
- Apex **HTTP Callouts**
- File upload using **Base64 encoding**
- Google Drive folder management
- Dynamic UI with **Lightning Web Components**
- Generating **PDF reports in Apex**
- Real-world Salesforce + Google integration

---

# 👩‍💻 Author

**Arpita Pati**

Salesforce Developer  
Focused on **LWC, Apex, Integration, and UI Development**

---

# ⭐ Support

If you like this project, give it a **Star ⭐ on GitHub**.
