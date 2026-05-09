# 📝 Django Notes App — Deployed on AWS EC2 + Amazon RDS MySQL

A full-stack **Django + React** notes application deployed on **AWS EC2** with **Amazon RDS MySQL** as the managed database service, running via **Docker Compose** with **Nginx** as a reverse proxy.

---

## 📐 Architecture

```
┌─────────────┐        ┌─────────────────────────────────────┐        ┌──────────────────┐
│             │  HTTP   │           AWS EC2 Instance          │  TCP   │  Amazon RDS      │
│   Browser   │───:80──▶│  ┌───────┐       ┌──────────────┐  │──3306─▶│  MySQL 8.0       │
│             │         │  │ Nginx │──────▶│ Django +     │  │        │                  │
│             │         │  │  :80  │       │ Gunicorn :8000│  │        │  notes_db        │
│             │         │  └───────┘       └──────────────┘  │        │                  │
└─────────────┘        └─────────────────────────────────────┘        └──────────────────┘
                        Docker Compose Network
```

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | React.js | Single-page notes UI |
| **Backend** | Django 4.1 + Django REST Framework | REST API for CRUD operations |
| **Web Server** | Gunicorn | WSGI HTTP server for Django |
| **Reverse Proxy** | Nginx | Routes traffic from port 80 to Django |
| **Database** | Amazon RDS MySQL 8.0 | Managed, persistent data storage |
| **Containerization** | Docker + Docker Compose | Packages and orchestrates services |
| **Cloud** | AWS EC2 (Ubuntu 22.04) | Hosts the application |

---

## 🛠️ Prerequisites

- **AWS Account** with access to EC2 and RDS services
- **GitHub Account** for version control
- **SSH Key Pair** (.pem file) for EC2 access
- Basic familiarity with Linux commands and Docker

---

## 🚀 Step-by-Step Deployment Guide

### Step 1: Create Amazon RDS MySQL Instance

1. Go to **AWS Console → RDS → Create Database**
2. Configure with these settings:

   | Setting | Value |
   |---------|-------|
   | Engine | MySQL 8.0 |
   | Template | Free Tier |
   | DB Instance Identifier | `database-1` |
   | Master Username | `admin` |
   | Master Password | *(your secure password)* |
   | DB Instance Class | `db.t3.micro` |
   | Storage | 20 GB gp2 |
   | Public Access | No |

3. **Create a Security Group** for RDS (`django-notes-rds-sg`):

   | Type | Port | Source |
   |------|------|--------|
   | MySQL/Aurora | 3306 | EC2 Security Group |

4. Wait for the RDS instance to become **Available**
5. **Note down the RDS Endpoint** (e.g., `database-1.xxxxx.ap-south-1.rds.amazonaws.com`)

---

### Step 2: Create the Database on RDS

Connect to RDS from your EC2 instance (after launching it) and create the database:

```bash
sudo apt-get install -y mysql-client

mysql -h <YOUR_RDS_ENDPOINT> -u admin -p<YOUR_PASSWORD>
```

```sql
CREATE DATABASE notes_db;
SHOW DATABASES;
EXIT;
```

---

### Step 3: Launch AWS EC2 Instance

1. Go to **AWS Console → EC2 → Launch Instance**
2. Configure with these settings:

   | Setting | Value |
   |---------|-------|
   | AMI | Ubuntu 22.04 LTS |
   | Instance Type | `t2.micro` (Free Tier) |
   | Key Pair | Create or select existing (.pem) |
   | Storage | 15 GB gp2 |

3. **Create a Security Group** for EC2 (`django-notes-ec2-sg`):

   | Type | Port | Source |
   |------|------|--------|
   | SSH | 22 | Your IP |
   | HTTP | 80 | 0.0.0.0/0 |
   | Custom TCP | 8000 | 0.0.0.0/0 *(optional, for testing)* |

> ⚠️ **Important:** EC2 and RDS must be in the **same VPC** for private network communication.

---

### Step 4: SSH into EC2 and Install Dependencies

```bash
# SSH into EC2
ssh -i "your-key.pem" ubuntu@<EC2-PUBLIC-IP>

# Update system
sudo apt-get update -y
sudo apt-get upgrade -y

# Install Docker, Docker Compose, Git, and MySQL client
sudo apt-get install -y docker.io docker-compose git mysql-client

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker

# Verify Docker is running
docker --version
```

---

### Step 5: Clone the Repository

```bash
git clone https://github.com/Nishan109/Notes-App-with-AWS-EC2-and-RDS-.git
cd Notes-App-with-AWS-EC2-and-RDS-
```

---

### Step 6: Configure Environment Variables

Create/update the `.env` file with your RDS credentials:

```bash
cat > .env << 'EOF'
DB_NAME=notes_db
DB_USER=admin
DB_PASSWORD=<YOUR_RDS_PASSWORD>
DB_PORT=3306
DB_HOST=<YOUR_RDS_ENDPOINT>
EOF
```

**Example:**
```
DB_NAME=notes_db
DB_USER=admin
DB_PASSWORD=MySecurePass123
DB_PORT=3306
DB_HOST=database-1.c906eaow6jf4.ap-south-1.rds.amazonaws.com
```

> 🔒 **Security:** Never commit your `.env` file to version control. It's listed in `.gitignore`.

---

### Step 7: Build and Start the Application

```bash
# Build and start containers in detached mode
docker compose up --build -d

# Wait for containers to initialize (~30 seconds)
sleep 30

# Verify containers are running
docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE        STATUS                   PORTS                                   NAMES
f4ec051c3634   nginx        Up About a minute        0.0.0.0:80->80/tcp                      nginx_cont
cf2d4f61d4ae   django_app   Up About a minute        0.0.0.0:8000->8000/tcp                  django_cont
```

> Django automatically runs `migrate` on startup via the docker-compose command.

---

### Step 8: Access the Application

Open your browser and navigate to:

```
http://<YOUR-EC2-PUBLIC-IP>
```

You should see the **Django Notes App** with a React frontend where you can create, edit, and delete notes.

---

### Step 9: Verify RDS Connectivity

Connect to RDS directly and check that your notes are stored:

```bash
mysql -h <YOUR_RDS_ENDPOINT> -u admin -p<YOUR_PASSWORD> notes_db
```

```sql
SHOW TABLES;
SELECT * FROM api_note;
EXIT;
```

**Expected output:**
```
+----------------------------+
| Tables_in_notes_db         |
+----------------------------+
| api_note                   |
| auth_group                 |
| auth_group_permissions     |
| auth_permission            |
| auth_user                  |
| ...                        |
+----------------------------+

+----+-------------------------+----------------------------+----------------------------+
| id | body                    | updated                    | created                    |
+----+-------------------------+----------------------------+----------------------------+
|  1 | This is my notes        | 2026-05-09 08:20:23.581748 | 2026-05-09 08:20:23.581804 |
|  3 | my name is nishan singh | 2026-05-09 08:20:56.559122 | 2026-05-09 08:20:56.559162 |
+----+-------------------------+----------------------------+----------------------------+
```

---

## 📁 Project Structure

```
django-notes-app/
├── api/                    # Django REST API app
│   ├── models.py           # Note model
│   ├── serializers.py      # DRF serializers
│   ├── urls.py             # API routes
│   └── views.py            # API views (CRUD)
├── mynotes/                # React frontend (pre-built)
│   └── build/              # Production build files
├── nginx/                  # Nginx reverse proxy config
│   ├── Dockerfile          # Nginx Docker image
│   └── default.conf        # Nginx proxy configuration
├── notesapp/               # Django project settings
│   ├── settings.py         # Database, middleware, etc.
│   ├── urls.py             # Root URL configuration
│   └── wsgi.py             # WSGI entry point
├── .dockerignore           # Files excluded from Docker build
├── .env                    # Environment variables (not in git)
├── .gitignore              # Files excluded from version control
├── docker-compose.yml      # Docker Compose orchestration
├── Dockerfile              # Django app Docker image
├── ec2-setup.sh            # EC2 instance bootstrap script
├── manage.py               # Django management CLI
├── Procfile                # Heroku process file
├── README.md               # This file
└── requirements.txt        # Python dependencies
```

---

## 🔧 Key Configuration Files

### `docker-compose.yml`

Orchestrates two services:
- **nginx** — Reverse proxy on port 80
- **django_app** — Django + Gunicorn on port 8000

> The local MySQL container has been **removed** since we use Amazon RDS.

### `nginx/default.conf`

```nginx
upstream django {
    server django_app:8000;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://django;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### `notesapp/settings.py` (Database Section)

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.getenv("DB_NAME"),
        'USER': os.getenv("DB_USER"),
        'PASSWORD': os.getenv("DB_PASSWORD"),
        'HOST': os.getenv("DB_HOST"),
        'PORT': os.getenv("DB_PORT"),
    }
}
```

---

## 🔍 Troubleshooting

### 502 Bad Gateway
- **Cause:** Nginx can't reach Django, or Django hasn't started yet
- **Fix:** Wait 30 seconds after `docker compose up`, then check:
  ```bash
  docker logs django_cont
  docker logs nginx_cont
  ```

### Unknown database error
- **Cause:** The database doesn't exist on RDS
- **Fix:** Connect to RDS and create it:
  ```bash
  mysql -h <RDS_ENDPOINT> -u admin -p
  CREATE DATABASE notes_db;
  ```

### Invalid HTTP_HOST header (underscore error)
- **Cause:** Nginx passes container name with underscore as Host header
- **Fix:** Use the `upstream` block in nginx config and `proxy_pass http://django;`

### Permission denied during Docker build
- **Cause:** Old MySQL data directory from local `db` container
- **Fix:**
  ```bash
  sudo rm -rf data/
  echo "data/" >> .dockerignore
  docker compose up --build -d
  ```

### Can't connect to RDS
- **Cause:** Security group misconfigured
- **Fix:** Ensure RDS security group allows inbound MySQL (3306) from EC2's security group

---

## 📋 Useful Commands

```bash
# Start the app
docker compose up --build -d

# Stop the app
docker compose down

# View Django logs
docker logs django_cont

# View Nginx logs
docker logs nginx_cont

# Restart Django
docker compose restart django_app

# Run Django migrations manually
docker exec django_cont python manage.py migrate

# Create Django superuser
docker exec -it django_cont python manage.py createsuperuser

# Access Django shell
docker exec -it django_cont python manage.py shell

# Connect to RDS MySQL
mysql -h <RDS_ENDPOINT> -u admin -p notes_db
```

---

## 🛡️ Security Notes

- ❌ **Never commit `.env`** with database credentials to version control
- 🔒 Set `DEBUG = False` in production (`notesapp/settings.py`)
- 🔑 Change `SECRET_KEY` to a unique, random value in production
- 🌐 Restrict `ALLOWED_HOSTS` to your domain/IP instead of `['*']`
- 🔐 Use **IAM roles** for EC2-to-RDS authentication in production
- 📡 Keep RDS **publicly inaccessible** (Private Access only)

---

## 🙏 Credits

- Original project by [Shubham Londhe](https://github.com/LondheShubham153/django-notes-app)
- Modified for AWS EC2 + RDS MySQL deployment

---

## 📄 License

This project is open source and available for educational purposes.

