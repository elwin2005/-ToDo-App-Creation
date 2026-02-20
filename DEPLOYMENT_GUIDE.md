# Deployment Guide for Todo App

This guide will help you deploy your MEAN Stack Todo Application to production.

## Option 1: Deploy on Render.com (Recommended)

### Backend Deployment

1. **Create Render Account**
   - Go to https://render.com
   - Sign up with GitHub

2. **Deploy Backend**
   - Click "New +" → "Web Service"
   - Connect your GitHub repo
   - Select the repository and branch
   - Set the following:
     - **Name:** `todo-app-backend`
     - **Root Directory:** `backend`
     - **Runtime:** Node
     - **Build Command:** `npm install`
     - **Start Command:** `npm start`

3. **Add Environment Variables**
   - In the Render dashboard, go to Environment
   - Add the following variables:
     ```
     MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/todo-app
     PORT=5000
     NODE_ENV=production
     ```

4. **Deploy**
   - Click "Deploy"
   - Wait for deployment to complete
   - Copy the deployed URL (e.g., https://todo-app-backend.onrender.com)

### Frontend Deployment

1. **Deploy Frontend on Vercel (Recommended)**
   - Go to https://vercel.com
   - Click "Import Project"
   - Select your GitHub repo
   - Set the following:
     - **Framework:** React
     - **Root Directory:** `frontend`
   - Add environment variable:
     ```
     REACT_APP_API_URL=https://todo-app-backend.onrender.com/api
     ```
   - Click "Deploy"

## Option 2: Deploy on Heroku

### Prerequisites
- Heroku CLI installed
- GitHub account

### Deploy Backend

1. **Login to Heroku**
   ```bash
   heroku login
   ```

2. **Create Heroku App**
   ```bash
   cd backend
   heroku create <app-name>
   ```

3. **Add MongoDB URI**
   ```bash
   heroku config:set MONGODB_URI=<your-connection-string>
   ```

4. **Deploy**
   ```bash
   git push heroku main
   ```

### Deploy Frontend

1. **Update API URL in .env**
   ```
   REACT_APP_API_URL=https://<your-heroku-app>.herokuapp.com/api
   ```

2. **Deploy on Vercel** (see Vercel section above)

## Option 3: Deploy with Docker

### Prerequisites
- Docker installed
- Docker Hub account

### Build Docker Images

1. **Build Backend Image**
   ```bash
   cd backend
   docker build -t <username>/todo-backend:latest .
   docker push <username>/todo-backend:latest
   ```

2. **Build Frontend Image**
   ```bash
   cd frontend
   docker build -t <username>/todo-frontend:latest .
   docker push <username>/todo-frontend:latest
   ```

### Deploy with Docker Compose

```bash
docker-compose up -d
```

## Option 4: Deploy on AWS

### Using Elastic Beanstalk

1. **Install EB CLI**
   ```bash
   pip install awsebcli
   ```

2. **Initialize Elastic Beanstalk**
   ```bash
   cd backend
   eb init -p node.js-14 todo-app-backend
   ```

3. **Set Environment Variables**
   ```bash
   eb setenv MONGODB_URI=<connection-string> NODE_ENV=production
   ```

4. **Deploy**
   ```bash
   eb create todo-app-env
   eb deploy
   ```

### Using S3 + CloudFront for Frontend

1. **Build React App**
   ```bash
   cd frontend
   npm run build
   ```

2. **Upload to S3**
   ```bash
   aws s3 cp build s3://your-bucket-name/ --recursive
   ```

3. **Configure CloudFront** for CDN

## Option 5: Deploy on DigitalOcean

### Using App Platform

1. **Create DigitalOcean Account**
   - Go to https://www.digitalocean.com/

2. **Create App**
   - Click "Create" → "App"
   - Connect GitHub repository
   - Configure build and run commands

3. **Add Environment Variables**
   - Set MongoDB URI and other variables

4. **Deploy**
   - Click "Deploy App"

### Using Droplet (VPS)

1. **SSH into your Droplet**
   ```bash
   ssh root@your-droplet-ip
   ```

2. **Install Node.js and MongoDB**
   ```bash
   curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs
   sudo apt-get install -y mongodb
   ```

3. **Clone Repository**
   ```bash
   git clone <your-repo-url>
   cd todo-app
   ```

4. **Install Dependencies**
   ```bash
   cd backend
   npm install
   cd ../frontend
   npm install
   npm run build
   ```

5. **Setup PM2 for Process Management**
   ```bash
   npm install -g pm2
   cd backend
   pm2 start server.js --name "todo-backend"
   pm2 startup
   pm2 save
   ```

6. **Configure Nginx**
   ```bash
   sudo apt-get install nginx
   sudo nano /etc/nginx/sites-available/default
   ```

   Add configuration:
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost:3000;
       }

       location /api {
           proxy_pass http://localhost:5000;
       }
   }
   ```

7. **Enable HTTPS with Let's Encrypt**
   ```bash
   sudo apt-get install certbot python3-certbot-nginx
   sudo certbot --nginx -d your-domain.com
   ```

## Environment Variables

### Backend (.env)

```env
# MongoDB Connection
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/todo-app?retryWrites=true&w=majority

# Server
PORT=5000
NODE_ENV=production
```

### Frontend (.env)

```env
REACT_APP_API_URL=https://your-backend-url.com/api
```

## Monitoring & Maintenance

### Monitor Application Health

1. **Check Backend Health**
   ```bash
   curl https://your-backend-url/api/health
   ```

2. **Monitor Logs**
   - Render: Check "Logs" tab
   - Heroku: `heroku logs --tail`
   - DigitalOcean: SSH and check application logs

### Database Backups

1. **MongoDB Atlas Backups**
   - Automatic daily backups
   - Manual backups in Backup tab

2. **Download Backups**
   ```bash
   mongodump --uri="mongodb+srv://username:password@cluster.mongodb.net/todo-app"
   ```

## Scaling

### Increase Performance

1. **Render**: Upgrade instance size
2. **Heroku**: Scale dynos
3. **DigitalOcean**: Upgrade droplet specs
4. **AWS**: Auto-scaling with load balancer

## Custom Domain

### Using Render

1. Go to Settings
2. Add Custom Domain
3. Update DNS records with provided values
4. Enable HTTPS

### Using Vercel

1. Go to Settings → Domains
2. Add your domain
3. Update DNS records

## Security Best Practices

1. **Use Environment Variables**: Store sensitive data securely
2. **Enable HTTPS**: Ensure all connections are encrypted
3. **CORS Configuration**: Restrict origins to your domain
4. **Input Validation**: Validate all user inputs
5. **Rate Limiting**: Implement rate limiting on API
6. **Database Security**: Use strong passwords, enable authentication
7. **Keep Dependencies Updated**: Regularly update npm packages

## Troubleshooting

### Backend Not Connecting to Database
- Check MongoDB URI in environment variables
- Verify network access in MongoDB Atlas
- Check connection timeout limits

### Frontend Not Loading
- Check CORS settings in backend
- Verify API URL in frontend .env
- Clear browser cache

### Memory/Performance Issues
- Check database indexes
- Implement caching
- Optimize API responses
- Use pagination for large datasets

## Next Steps

1. Setup monitoring and alerting
2. Configure CI/CD pipeline
3. Add logging and analytics
4. Implement authentication
5. Add more features based on user feedback

---

For more help, check the README.md or contact support.
