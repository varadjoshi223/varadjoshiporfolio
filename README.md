# Varad Joshi — Portfolio

A responsive personal portfolio showcasing Varad Joshi's projects, technical skills, certifications, achievements, and experience.

**GitHub repository:** [varadjoshi223/varadjoshiporfolio](https://github.com/varadjoshi223/varadjoshiporfolio)

## Website features

- Responsive portfolio website built with HTML, CSS, and JavaScript
- Project pages and project images
- Skills, certifications, and achievements
- Contact form
- Bootstrap-based layout and Bootstrap Icons

## Project structure

```text
.
├── index.html
├── assets/
│   ├── css/
│   ├── js/
│   └── img/
├── projects/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
└── README.md
```

## GitHub Actions

The CI workflow runs on pushes and pull requests targeting `main`. It checks for the website's main files and uploads the site as a workflow artifact.

The AWS deployment workflow is started manually from **GitHub → Actions → Deploy Portfolio to AWS → Run workflow**. It syncs the repository's website files to an S3 bucket and, when configured, invalidates the CloudFront cache.

### Required GitHub repository secrets

Add these under **Settings → Secrets and variables → Actions**:

| Secret | Value |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | AWS access key for deployment |
| `AWS_SECRET_ACCESS_KEY` | Matching AWS secret access key |
| `AWS_REGION` | Region containing the S3 bucket, such as `ap-south-1` |
| `S3_BUCKET_NAME` | S3 bucket name, without the `s3://` prefix |
| `CLOUDFRONT_DISTRIBUTION_ID` | CloudFront distribution ID, if using CloudFront |

The AWS identity needs permission to upload and delete objects in the destination bucket. For cache invalidation it also needs permission to create CloudFront invalidations. The deploy workflow uses `aws s3 sync --delete`, which removes destination objects that are absent from the repository upload.

## Deploy manually with AWS CLI

If you have AWS CLI installed and configured, you can upload the site from the project directory:

```bash
aws s3 sync . s3://YOUR_BUCKET_NAME \
  --delete \
  --exclude ".git/*" \
  --exclude ".github/*" \
  --exclude "README.md" \
  --exclude ".gitignore" \
  --exclude ".DS_Store"
```

Replace `YOUR_BUCKET_NAME` with your bucket name. If the site uses CloudFront, invalidate its cache after uploading:

```bash
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

## Local preview

Open `index.html` in a browser, or serve the project directory with a local static web server. The site uses relative asset paths, so keep the `assets/` and `projects/` folders alongside `index.html`.
