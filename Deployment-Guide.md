# Deployment Guide

## Current Setup
- **Hosting**: GitHub Pages
- **Domain**: anagha.me
- **Branch**: main
- **Status**: ✅ Active

## Deployment Process

1. Make changes to your files
2. Commit changes:
   git add .
   git commit -m "Your commit message"
   git push origin main
   3. GitHub Pages automatically deploys (usually within 1-2 minutes)

## Custom Domain Setup

The domain `anagha.me` is configured via:
- CNAME file in repository root
- DNS A records pointing to GitHub Pages IPs

## Troubleshooting Deployment

- **Changes not showing**: Wait 1-2 minutes, then hard refresh
- **Domain not working**: Check DNS records and CNAME file
- **Build errors**: Check GitHub Pages settings for build errors