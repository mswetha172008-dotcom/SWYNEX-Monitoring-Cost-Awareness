# SWYNEX Monitoring and Cost Awareness

Deployment monitored: https://swynex-basic-cloud-deployment.netlify.app
(Static site hosted on Netlify, code on GitHub)

## 1. Logs and Status Checks
- Netlify Deploys tab: shows every deploy with status (Published / Failed) and deploy logs.
- Netlify Project overview: shows the site is Public and the last Published time.
- Manual status check: open the live URL and confirm the page loads ("Hello from the Cloud!").
- GitHub commit history: shows when each change was made.

## 2. Simple Alert Idea
- Enable Netlify deploy notifications (email) for "Deploy failed" and "Deploy succeeded".
- Use a free uptime monitor (for example UptimeRobot) to check the live URL every 5 minutes and send an email if the site is down.

## 3. Cost Checklist
- [x] Using the Netlify free plan (no charges for this static site).
- [x] GitHub repository is free (public).
- [x] No paid add-ons, custom domain or extra services enabled.
- [x] Check Netlify usage (bandwidth and build minutes) regularly.
- [x] Delete the project if it is no longer needed.

## 4. Access-Control Checklist
- [x] Only I have write access to the GitHub repository.
- [x] Netlify GitHub app is limited to selected repository only (not all repos).
- [x] No passwords, tokens or API keys stored in the repository.
- [x] Two-factor authentication enabled on GitHub (recommended).
- [x] Project is public by choice because it is a demo site with no private data.

## 5. Learnings
Learned how to check deployment health through logs and status checks, set up basic alerts, and keep cloud costs and access under control.
