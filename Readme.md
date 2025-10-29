# Haint Web Portfolio

Portfolio website deployed automatically to AWS S3 using GitHub and CodePipeline.

## 🚀 Deployment Flow

```
GitHub Push → CodePipeline Trigger → S3 Deployment → Live Website
```

## 📦 Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Hosting**: AWS S3 Static Website
- **CI/CD**: AWS CodePipeline
- **Source Control**: GitHub

## 🛠️ Setup Instructions

1. **Create S3 Bucket** (haint-web)

   - Enable static website hosting
   - Configure bucket policy for public access

2. **Setup GitHub Connection**

   - Create connection in CodePipeline
   - Authorize GitHub access

3. **Create CodePipeline**

   - Source: GitHub (Version 2)
   - Deploy: S3 with file extraction

4. **Push to Deploy**
   ```bash
   git add .
   git commit -m "Update website"
   git push origin main
   ```

## 📂 Project Structure

```
.
├── index.html          # Main page
├── error.html          # 404 error page
├── css/
│   └── style.css      # Styles
├── js/
│   └── script.js      # JavaScript
└── README.md          # This file
```

## 🌐 Live Demo

Website URL: `http://haint-web.s3-website-ap-southeast-1.amazonaws.com`

## 📝 License

MIT License - feel free to use this project!

---

**Deployed with ❤️ using AWS CodePipeline**
