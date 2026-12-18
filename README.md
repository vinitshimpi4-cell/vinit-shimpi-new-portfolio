# Vinit Shimpi — AWS Cloud & DevOps Portfolio

Premium dark single-page portfolio for **Vinit Shimpi** (Pune, Maharashtra), built as one static `index.html` file — no build step, no dependencies. Inspired by modern DevOps portfolios: hero, interactive CI/CD pipeline demo, featured project cards with live links, honest skills map, about/education and contact.

**Branding:** #buildwithvinit · [LinkedIn](https://www.linkedin.com/in/vinit-shimpi-7a432b436/) · [GitHub](https://github.com/vinitshimpi4-cell) · vinitshimpi4@gmail.com

## What's inside

- `index.html` — the whole site (HTML + CSS + JS in one file)
  - Hero with availability badge and stats
  - Interactive CI/CD pipeline demo (Code → Test → Docker → Push → Kubernetes → AWS) with simulated log and a "simulate test failure" mode
  - Project cards: Serverless WhatsApp Chat, AccuKnox assignment, Real-Time Chat, NGINX 5 Websites, Netflix Jenkins, Terraform Streamflix, ECS/ECR
  - Skills, education (B.Com 2026), Itvedant DevOps with AWS (currently pursuing), contact

## Option 1 — Deploy on Amazon S3 + CloudFront (GUI)

This is the same architecture used by the reference portfolio, and it becomes a project in itself.

1. **Create S3 bucket** — AWS Console (ap-south-1) → S3 → Create bucket, e.g. `vinit-shimpi-portfolio`. Keep "Block all public access" **ON** (CloudFront will serve it privately).
2. **Upload** `index.html` into the bucket.
3. **Create CloudFront distribution** — CloudFront → Create distribution → Origin = your S3 bucket → Origin access = **Origin Access Control (OAC)**, create new OAC → Viewer protocol = Redirect HTTP to HTTPS → Default root object = `index.html` → Create.
4. **Update bucket policy** — CloudFront shows a banner with a policy; copy it into S3 → bucket → Permissions → Bucket policy. This lets only CloudFront read the bucket.
5. **Custom error page (SPA fallback)** — CloudFront → Error pages → 403 and 404 → response page `/index.html`, response code 200.
6. Open the distribution domain (`https://xxxx.cloudfront.net`) — portfolio is live.
7. **Update later:** upload new `index.html` to S3, then CloudFront → Invalidations → Create invalidation → `/*`.
8. **Custom domain (optional):** request a certificate in ACM (us-east-1), add alternate domain name in CloudFront, point DNS (Route 53 alias) to the distribution.

**Cost:** S3 + CloudFront for a portfolio is near-zero (pennies per month at low traffic; CloudFront free tier covers 1 TB/month for the first year).

## Option 2 — GitHub Pages (free, fastest)

1. Create a public repo, e.g. `vinit-portfolio`, and push `index.html` + this README.
2. Repo → Settings → Pages → Branch `main`, folder `/ (root)` → Save.
3. Live at `https://vinitshimpi4-cell.github.io/vinit-portfolio/` in 1–2 minutes.

## Cleanup

- CloudFront: disable distribution, wait for deployment, then delete; empty and delete the S3 bucket.
- GitHub Pages: Settings → Pages → unpublish, or delete the repo.

---

Built by Vinit Shimpi · #buildwithvinit
