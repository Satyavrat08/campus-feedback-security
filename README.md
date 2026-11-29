# Campus Feedback

Static college feedback page for the module **OS, Application & Cloud Security (CSSF4023P)**.

The site is HTML, CSS, and JavaScript only. It checks the form in the browser and displays accepted feedback as plain text. It does not call AWS, and it does not contain AWS credentials.

Nothing in this repository has been deployed. The live Amplify URL and the S3 bucket do not exist until you create them in your own AWS account.

## Run it locally

You can open the file directly:

1. Go to the `campus-feedback` folder.
2. Double-click `index.html`, or run:

```powershell
Start-Process "C:\Users\HP\campus-feedback\index.html"
```

Relative links load `css/style.css` and `js/script.js` from the same folder, so a local server is optional.

To serve it over HTTP instead:

```powershell
cd C:\Users\HP\campus-feedback
python -m http.server 5500
```

Then open `http://127.0.0.1:5500/`. If `python` is not installed, use `py -m http.server 5500`.

## What the form checks

| Field | Rule |
| --- | --- |
| Full Name | Required, 2 to 80 characters after trimming |
| Email Address | Required, practical email format after trimming |
| Feedback | Required, 10 to 500 characters after trimming |

Spaces at the start and end of each field are removed before the checks run. Validation messages appear under the field that failed. A successful submit shows the trimmed values as text, then clears the form.

Try this feedback value. It must appear as words on the page and must not open an alert:

```text
<script>alert("test")</script>
```

Client-side checks can be bypassed. They are not complete security. A real system would validate and encode the same data again on a server before saving it.

## Project layout

```text
campus-feedback/
├── index.html
├── amplify.yml
├── css/style.css
├── js/script.js
├── assets/
├── docs/AWS-S3-GUIDE.md
├── docs/REPORT-GUIDE.md
├── sample-files/
├── README.md
└── .gitignore
```

`amplify.yml` tells Amplify Hosting that this is a static site and that the site root is the repository root. `index.html` stays in the root so Amplify can serve it.

## Put the project on GitHub

Git was not available in the environment used to create these files. Install [Git for Windows](https://git-scm.com/download/win), close and reopen the terminal, then run the commands below.

Create an empty GitHub repository named `campus-feedback`. Do not add a README, `.gitignore`, or licence in the GitHub form, because those files already exist locally.

PowerShell:

```powershell
cd C:\Users\HP\campus-feedback
git init
git add .
git status
git commit -m "Add the secure campus feedback static site."
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/campus-feedback.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username. If GitHub asks you to sign in, use the browser prompt or a personal access token. Do not put the token in any project file.

Confirm the push on GitHub. You should see `index.html` in the root of the repository.

## Deploy with AWS Amplify Hosting

These steps connect the GitHub repository to Amplify. Complete them in your AWS account. Copy the URL that Amplify shows you. Do not invent one.

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/).
2. Search for **Amplify** and open it.
3. Choose **Create new app**. If your console says **Deploy an app** or **Get started** under Hosting, use that. The labels vary by account.
4. Select **GitHub** as the source provider.
5. When AWS asks to authorise GitHub, install or update the **Amplify GitHub App** and grant it access to the `campus-feedback` repository only.
6. Return to Amplify. Choose the `campus-feedback` repository and the `main` branch.
7. Confirm the app name, for example `campus-feedback`.
8. On the build settings page, Amplify should detect `amplify.yml`. The file sets `baseDirectory` to `/` and publishes the static files, including `index.html`. If the console shows a generated spec that builds a framework app, replace it with the spec in `amplify.yml`.
9. Do not add environment variables. This site does not need secrets. Do not paste AWS access keys anywhere in the app or the repository.
10. Review the settings and start the deployment.
11. Wait until the provision, build, and deploy phases each finish successfully. Open the build log if a phase fails. A failed build is not a live site.
12. On the application page, copy the URL Amplify displays. It usually looks like `https://main.<app-id>.amplifyapp.com`, where `<app-id>` is assigned by AWS. Open that URL and test the form there.

The deployed site is the static page only. Amplify Hosting for this project does not create the private S3 bucket described in the second practical. That bucket is a separate task.

## Amazon S3 practical

Follow [docs/AWS-S3-GUIDE.md](docs/AWS-S3-GUIDE.md). Create a private bucket, block all public access, enable SSE-S3 and versioning, and upload the two dummy files in `sample-files/`.

Do not turn off Block Public Access. Do not add a public bucket policy. Do not upload confidential files.

## Screenshots you need to capture

Capture these yourself after the site and the AWS resources exist. Placeholders and captions are in [docs/REPORT-GUIDE.md](docs/REPORT-GUIDE.md).

1. Source code showing validation and `textContent` output handling.
2. Amplify deployment or build status, with the real application URL visible.
3. Empty-field or invalid-email validation on the running site.
4. A normal successful submission, and the XSS payload shown as plain text with no alert.
5. S3 bucket overview with the bucket name and Region.
6. Block Public Access settings, all enabled.
7. Default encryption set to SSE-S3.
8. Bucket versioning enabled.
9. The two uploaded objects and their encryption details.
10. The browser address bar and the Access Denied response for an object URL while you are not authenticated.

## Report

Use [docs/REPORT-GUIDE.md](docs/REPORT-GUIDE.md) as the outline for the written submission. Replace the student placeholders with your own details.
