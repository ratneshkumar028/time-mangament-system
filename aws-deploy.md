# Deploying Time Manager to AWS

## Recommended starting size

For this small Flask + SQLite app, use an **EC2 t3.small (2 GiB RAM)** with Ubuntu Server 24.04 LTS. It leaves room for the OS, Docker, and the app container. A t3.micro (1 GiB) can run a low-traffic trial, but has little headroom. Choose an AWS region close to your users. A load balancer, RDS, or Kubernetes is unnecessary for a personal or small single-instance deployment.

## Deploy on one EC2 instance

1. In AWS Console, open **EC2 → Launch instance**. Choose Ubuntu Server 24.04 LTS, instance type `t3.small`, and create or select an SSH key pair. Use a 16 GiB or larger gp3 root disk.
2. Create a security group. Allow SSH (TCP 22) **only from your current IP**. For an initial browser check, optionally allow TCP 5050 only from your current IP. Do not expose SSH or the app port to all IPs.
3. Launch the instance and connect using EC2 Instance Connect or SSH with your key.
4. Install Docker Engine and the Compose plugin using [Docker's official Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/). Log out and reconnect after adding your user to the `docker` group, or prefix Docker commands with `sudo`.
5. Clone this project onto the instance:

   ```bash
   git clone YOUR_REPOSITORY_URL time-manager
   cd time-manager
   ```

6. Build and start the app:

   ```bash
   docker compose up -d --build
   docker compose ps
   docker compose logs --tail=100 timemanager
   ```

7. Test locally on the instance:

   ```bash
   curl -f http://localhost:5050/health
   ```

   For a temporary browser check, allow TCP 5050 from your own IP in the security group and open `http://EC2-PUBLIC-IP:5050`. Remove that rule when finished.

## Before public production use

The compose file serves plain HTTP on port 5050. For a public site, put a domain name and HTTPS reverse proxy (such as Caddy or Nginx with Let's Encrypt) in front of the app. Expose only ports 80 and 443 to the internet and keep port 5050 private to the instance. Restrict SSH to your IP or use AWS Systems Manager Session Manager.

The SQLite database lives in a named Docker volume. A volume survives container replacement, but it is not a backup and is tied to this host. Back it up regularly and before instance replacement. Store backups outside the instance, such as in a private S3 bucket, and restrict access to that bucket.

## Updating the app

From the project directory after pushing changes to the repository:

```bash
git pull
docker compose up -d --build
curl -f http://localhost:5050/health
```

Keep the instance and Docker packages updated, and verify a database backup before changing or replacing the EC2 instance.
