# 📄 **README.md**

```markdown
# 🌐 Static Website – Azure Static Web Apps Deployment

This project is a simple and responsive **static website** built using **HTML, CSS, and JavaScript**, designed to demonstrate deployment skills on **Azure Static Web Apps** and integration with **Azure DevOps pipelines**.  
It is part of my personal portfolio showcasing hands-on experience with cloud hosting and CI/CD automation.

---

## 🚀 Features
- Fully static web application  
- Clean and minimal UI  
- No frameworks required (HTML, CSS, JavaScript only)  
- Hosted on **Azure Static Web Apps**  
- Automated CI/CD using **Azure Pipelines**  
- Every push to `main` triggers an automatic deployment  

---

## 🧰 Tech Stack
- **Frontend:** HTML, CSS, JavaScript  
- **Cloud Hosting:** Azure Static Web Apps  
- **CI/CD:** Azure DevOps Pipeline (YAML)  

---

## 📁 Project Structure
```

/
│── index.html      # Main webpage
│── style.css       # Styling for UI
│── script.js       # JavaScript functionality
│── pipelines.yml   # Azure DevOps CI/CD pipeline

```

---

## ⚙️ CI/CD Pipeline (Azure DevOps)
The repo includes a `pipelines.yml` that:
1. Triggers on pushes to `main`
2. Builds the static site (no build commands required)
3. Deploys automatically to Azure Static Web Apps

---

## 🌩 Deployment Setup
- The **app location** is the root directory (`/`)
- No build output folder is required (no `dist/` or `build/`)
- Azure automatically picks up `index.html` as the homepage

---

## 🎯 Purpose of This Project
This project highlights:
- My understanding of Azure Static Web Apps  
- Ability to configure CI/CD pipelines  
- Experience with cloud-based hosting  
- Clean and organized frontend development  