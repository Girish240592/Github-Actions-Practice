# DevOps Engineer Portfolio

Responsive static portfolio for Girish Rode, an aspiring AWS DevOps Engineer.

## Preview
Open `portfolio/index.html` in a browser.

## Customize before sharing
Add your verified achievements, professional email, LinkedIn profile, resume, and completed project URLs. Keep in-progress technologies marked as learning.

## EC2 deployment
1. Install Ubuntu Nginx and Git.
2. Clone this repository into `/var/www/Github-Actions-Practice`.
3. Configure Nginx `root /var/www/Github-Actions-Practice/portfolio;` and `index index.html;`.
4. Run `sudo nginx -t` before reloading Nginx.
5. Set DNS A record and allow HTTP 80 / HTTPS 443 in the EC2 security group.
6. Install a Let's Encrypt certificate via Certbot once DNS is correct.

This project does not yet include an automated CI/CD deployment workflow. Never commit API keys, cloud credentials, or SSL private keys.
