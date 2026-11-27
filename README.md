# portfolio-website
my Responsive portfolio hosted on Amazon S3
# Personal Portfolio Website

A responsive portfolio built with semantic HTML5, CSS3 and JavaScript, hosted on Amazon S3 static website hosting.

Live site: http://olagoke-portfolio-2026.s3-website.eu-north-1.amazonaws.com

## Sections
About, technical skills, projects, experience, education and contact.

## Features
- Responsive layout for desktop and mobile
- Light and dark mode that follow the device setting
- Mobile menu written in JavaScript
- Animated 802.1X login log on the home page, which respects reduced-motion settings

## Deployment on AWS
1. Created an S3 bucket in eu-north-1 and turned off Block Public Access.
2. Uploaded `index.html` (and `error.html`) to the bucket root.
3. Enabled static website hosting with `index.html` as the index document.
4. Added a bucket policy that allows public `s3:GetObject` on the bucket's objects.
5. Tested the live site through the S3 website endpoint.

## Custom DNS
No domain was purchased. To use one, I would name the bucket after the domain and add a Route 53 alias A record pointing to the S3 website endpoint. CloudFront with an ACM certificate would add HTTPS.
