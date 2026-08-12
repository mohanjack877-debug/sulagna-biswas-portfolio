# Sulagna Biswas — Portfolio

A production-ready, multi-page static portfolio built only from the supplied résumé and case-study sources.

## Publish on GitHub Pages

1. Upload the contents of this folder to a GitHub repository.
2. In **Settings → Pages**, choose **Deploy from a branch**.
3. Select the repository branch and the root folder.
4. Save. No build command or dependency installation is required.

All links and assets use relative paths, so the site works at either a user/organisation Pages URL or a project subpath.

## Local review

Open `index.html` directly, or serve the folder with any basic static server. The website uses only HTML, CSS, vanilla JavaScript, local images and the résumé PDF.

## Structure

```text
index.html
about.html
resume.html
404.html
work/
  kyc-3.html
  investment-journey.html
  payments.html
  onboarding-2.html
  portfolio-redesign.html
  app-landing.html
  systems.html
  content-craft.html
assets/
  css/style.css
  js/main.js
  images/
  resume/sulagna-resume.pdf
PROOF-ASSET-MANIFEST.md
CONTENT-VALIDATION.md
```

## Source and privacy policy

- Product evidence is extracted from the supplied PDFs, not recreated.
- KYC banking details and investment identity/email fields are redacted in public images.
- Onboarding screens containing PAN/name values are omitted.
- Source case-study PDFs are not shipped because some contain sensitive screen data.
- The phone number in the résumé is not displayed on the public HTML pages.

See `PROOF-ASSET-MANIFEST.md` for evidence provenance and `CONTENT-VALIDATION.md` for the full source audit and conflict handling.
