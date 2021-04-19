# UNT Server Management

This website is currently being hosted on a UNT virtual machine. You can access this hosted instance at <http://10.144.192.198/> but you **must** be on the UNT VPN!


**Please contact the IT managers below to request permissions to remotely access the server!**

Alejo Ponce (System Administrator) - <alejo.ponce@unt.edu> <br>
Jim Byford (Senior IT Support Manager) - <jim.byford@unt.edu>

## Server Information
**IP Address:** 10.144.192.198 <br>
**Hostname:** srcapdesignunte.unt.ad.unt.edu <br>
**OS:** Windows Server 2016

## Current Setup

#### MongoDB Server

- Database location: `C:\data\db\`
- Running on port `27017` (default)
- Runs as an automatic service on startup.

#### Node.js + Express API

- Root directory: `C:\Campd-Capstone\`
- Node instance runs on port `5000`
- Always running **production build** of the React app!
- Server persistance and auto-start is handled by [PM2](https://pm2.keymetrics.io/)

#### Windows Server Configuration

- Managed with Internet Information Services (IIS) Manager
- Default website
- Uses the URL Rewrite plugin to direct traffic to the Node instance on port `5000`

## Improvements Needed

1. This website currently has no SSL or HTTPS configuration. Contact the IT administrators above to get a valid SSL certificate.
2. This website has no domain name. Contact the IT administrators above to ask about using a domain name.
3. This website is not available outside of the UNT network. Contact the IT administrators above to ask about allowing outside traffic.