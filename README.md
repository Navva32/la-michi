# La Michi — Multi-branch sales system with an AI assistant

A Django + PostgreSQL application that replaced paper notebooks and WhatsApp messages as the sales record for a popsicle and beverage franchise, deployed end to end on AWS with an assistant that answers plain-language questions about the business data.

**[▶ Demo video](https://youtu.be/n39fcSU4ADw)** — the application running, since the deployment has been taken down to stop the AWS charges.

Built solo: requirements, data model, application, infrastructure and documentation.

---

## The problem

The franchise ran several branches with no shared system. Each location recorded sales on paper or in its own spreadsheet, so the owner could not see what any branch was selling without collecting and consolidating files by hand. Staff, branch managers and the owner all needed different views of the same data, and none of them were technical.

## What it does

- **Role-based access** — owner, manager and employee, each scoped to what they need to see.
- **Multi-branch sales registration** with automatic totals per sale.
- **Product catalogue** shared across branches, with category filtering.
- **Dashboard** with key metrics and a 7-day trend.
- **AI assistant** that answers questions about the business data and suggests actions, without the owner learning a reporting tool.

## Stack

Django 6 · PostgreSQL · Bootstrap 5 · Chart.js · Amazon Bedrock (Claude 3.5 Haiku) · AWS EC2, RDS, IAM · Nginx · Gunicorn · Ubuntu Server

---

## Architecture

![AWS architecture](architecture.png)

A request arrives over HTTP to **Nginx** on the EC2 instance, which acts as reverse proxy and hands it to **Gunicorn**, the WSGI server running the Django application. Django reads and writes business data in a managed **PostgreSQL** instance on **RDS**. When a user asks the assistant a question, the application calls **Amazon Bedrock** through the AWS SDK.

### Design decisions and why

**IAM role instead of credentials in the code.** The EC2 instance carries a role scoped to Bedrock, so nothing has to store an access key. Credentials committed to a repository are the most common way a project like this leaks; removing them entirely was cheaper than managing them.

**RDS with no public access.** The database is reachable only from the application instance, never from the internet. Connection details and other configuration live in environment variables, not in the codebase.

**A managed database rather than PostgreSQL on the same instance.** It costs more, but backups, patching and recovery stop being my problem — the right trade for a client with no one to operate a server.

**A rules-based fallback behind the AI feature.** If Bedrock is slow or unavailable, the assistant still answers from predefined rules instead of failing. The user never sees an error caused by a dependency they do not know exists.

**Nginx and Gunicorn split.** Nginx handles connections and static files, Gunicorn runs the application. Standard, but it is what lets the app be restarted or updated without dropping incoming requests at the edge.

---

## Data model

![Entity-relationship diagram](erd.png)

The model is built around the branch. Every user and every sale belongs to one *sucursal*, which is what makes per-location reporting possible without duplicating data or running a separate system per site.

- **Sucursal** is the anchor. Users and sales both reference it, so any figure can be sliced by location.
- **Usuario** carries a role field and a branch reference. That pair drives permissions: staff see their own branch, the owner sees everything.
- **Venta** and **Detalle Venta** split the sale header from its line items, so one sale can hold several products and keep the unit price it was actually sold at. Storing the price on the line item means historical sales stay correct when a product price changes later.
- **Producto** holds the catalogue shared across branches.

---

## What a production version would need

The architecture above is deliberately a single-instance design, sized for one franchise with a handful of branches. Scaling it would mean:

- An Application Load Balancer and an auto-scaling group, so the EC2 instance stops being a single point of failure.
- HTTPS terminated at the load balancer with a managed certificate, replacing plain HTTP on port 80.
- Multi-AZ on RDS, plus a tested restore procedure rather than trusting that backups exist.
- Static assets served from S3 and CloudFront instead of from the application instance.
- Caching or batching on the Bedrock calls, which are the only per-request cost that grows with usage.

## Roadmap

- Inventory management with automatic stock deduction
- Report exports to Excel and PDF
- Critical-stock notifications
- CI/CD automation

---

## Running it locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # set DB credentials and AWS region
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Bedrock calls require AWS credentials with access to the model; without them the assistant falls back to its rules-based responses.

---

**Diego Domínguez Nava** · [LinkedIn](https://linkedin.com/in/diegoanava) · d_dominguezn@hotmail.com
