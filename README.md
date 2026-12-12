# Nirveena
### A Full-Stack Real Estate Platform — Built from Product Vision to Production

<p align="center">
  <strong>A modern digital platform for discovering, exploring, and managing real-estate projects.</strong>
</p>

<p align="center">
  <a href="https://nirveena.com">Live Website</a> • Product Engineering • Full-Stack Development • AWS Cloud Architecture
</p>

---

## Overview

**Nirveena is a real-estate web platform conceived, engineered, and deployed to deliver a streamlined digital experience for property discovery and project management.**

The platform combines a customer-facing property discovery experience with administrative content management. Project information, images, blogs, and customer enquiries are managed through a centralized backend.

Rather than treating this as a static website, Nirveena was approached as a product engineering initiative—with attention to application architecture, maintainability, cloud infrastructure, data management, SEO, and real-world deployment.

The project represents end-to-end engineering ownership across frontend development, backend engineering, database integration, AWS deployment, and production operations.

**Live Application:** [https://nirveena.com](https://nirveena.com)

## Product Vision

The vision behind Nirveena is to establish a digital presence for real-estate projects that makes property information accessible, organized, and engaging for prospective customers while simplifying content management for administrators.

### Product Objectives

- Provide a seamless property discovery experience.
- Present real-estate projects through dedicated detail pages and image galleries.
- Centralize project and content management.
- Enable prospective customers to submit enquiries.
- Improve discoverability through SEO-friendly architecture.
- Establish a cloud-hosted application foundation.

## Key Features

### Property Discovery
- Dynamic real-estate project listings.
- Dedicated project detail pages.
- SEO-friendly slug-based URLs.
- Project image galleries.
- Organized project information and presentation.

### Content Management
- Administrative CRUD operations for project content.
- Project image management.
- Image display ordering.
- Excel-based project data import.
- Image validation and filtering.

### Customer Engagement
- Customer enquiry functionality.
- WhatsApp contact actions.
- Click-to-call functionality.

### Content & SEO
- Blog management.
- Page-specific SEO metadata.
- Sitemap generation.
- Structured data / schema markup.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| API Framework | Express.js |
| Database | PostgreSQL |
| Database Hosting | Amazon RDS |
| Backend Hosting | AWS EC2 (t3.micro) |
| Frontend Hosting | Amazon S3 |
| Content Delivery | Amazon CloudFront |
| Media Storage | Amazon S3 |
| Process Management | PM2 |
| Web Server / Reverse Proxy | Nginx |
| Website Domain | nirveena.com |
| API Domain | api.nirveena.com |

## System Architecture

Nirveena follows a distributed full-stack architecture in which the frontend, backend API, relational database, and media storage are separated into distinct components.

```mermaid
flowchart TD
    USER["Website Visitor / Admin"]

    subgraph FRONTEND["Frontend Layer"]
        CF["Amazon CloudFront"]
        S3WEB["Amazon S3 - Frontend Build"]
        REACT["React Application"]
        CF --> S3WEB --> REACT
    end

    subgraph BACKEND["Backend Layer"]
        API["api.nirveena.com"]
        NGINX["Nginx"]
        PM2["PM2 Process Manager"]
        EXPRESS["Node.js + Express API"]
        API --> NGINX --> PM2 --> EXPRESS
    end

    subgraph DATA["Data Layer"]
        RDS["Amazon RDS"]
        PG["PostgreSQL"]
        RDS --> PG
    end

    subgraph MEDIA["Media Storage"]
        S3IMG["Amazon S3 - Property Images"]
    end

    USER --> CF
    REACT --> API
    EXPRESS --> RDS
    REACT --> S3IMG
```

### Architecture Overview

**Frontend:** The React application handles the user interface, property presentation, project navigation, blogs, and customer interactions.

**Backend:** The Express application exposes APIs for project data, content management, customer enquiries, and database operations.

**Database:** PostgreSQL provides structured relational storage for projects, images, customers, enquiries, administrative data, and blog content.

**Cloud Infrastructure:** AWS services provide frontend hosting, backend compute, database hosting, and media storage.

## Database Design

The application uses PostgreSQL as its primary relational database.

### Core Entities

| Entity | Description |
|---|---|
| `projects` | Real-estate project information |
| `project_images` | Project-associated image references |
| `admins` | Administrative data |
| `customers` | Customer-related information |
| `enquiries` | Customer enquiry records |
| `blogs` | Blog content |

### Conceptual Entity Relationships

```mermaid
erDiagram
    PROJECTS ||--o{ PROJECT_IMAGES : contains
    CUSTOMERS ||--o{ ENQUIRIES : submits

    PROJECTS {
        int id
        string slug
    }

    PROJECT_IMAGES {
        int id
        int project_id
        string image_url
        int display_order
    }

    CUSTOMERS {
        int id
    }

    ENQUIRIES {
        int id
        int customer_id
    }

    ADMINS {
        int id
    }

    BLOGS {
        int id
        string slug
    }
```

The database separates project metadata from image references, allowing projects to have multiple images without storing image binaries directly in the relational database.

> This ER diagram is a conceptual overview. Confirm exact columns, constraints, and relationships against the deployed schema before treating it as authoritative.

## AWS Deployment Architecture

The application is deployed using AWS infrastructure.

### Frontend Deployment

`React application → Production build → Amazon S3 → Amazon CloudFront → nirveena.com`

CloudFront distributes frontend assets, while S3 stores the production frontend build.

### Backend Deployment

`Node.js / Express → AWS EC2 → PM2 → Nginx → api.nirveena.com`

The backend is hosted on an EC2 t3.micro instance. PM2 manages the Node.js application process, and Nginx is part of the backend server setup.

### Database Deployment

PostgreSQL is hosted on Amazon RDS and accessed by the backend application.

### Media Storage

Property images are stored in Amazon S3. The application maintains image references in PostgreSQL and uses those references to render images on the frontend.

## Engineering Decisions

### 1. Separating Frontend and Backend
The frontend and backend are independently deployed. This supports separate development and deployment workflows and gives each layer a clear responsibility.

### 2. PostgreSQL for Structured Data
A relational database manages project information, associated images, customer records, enquiries, and blog content, providing a structured foundation for data relationships and consistency.

### 3. Amazon S3 for Image Storage
Property images are stored in object storage rather than directly in PostgreSQL. This separates application metadata from media assets and avoids storing image binaries in the primary relational database.

### 4. CloudFront for Content Delivery
CloudFront provides CDN-based delivery for frontend assets, improving content distribution and reducing the need to serve static files directly from the application server.

### 5. Slug-Based Project URLs
Dedicated project slugs provide readable, shareable URLs and support search-engine-friendly project pages.

### 6. PM2 for Process Management
PM2 provides process management capabilities for the backend Node.js application, including monitoring and restart handling.

## Engineering Challenges

Nirveena involved practical engineering and deployment challenges beyond application development.

### Production Deployment & Availability
Managing a live application across EC2 and RDS required troubleshooting backend availability, database startup behavior, and application restart scenarios.

### Image Delivery
Property images were managed separately through S3. Image rendering issues required investigating image references, storage accessibility, and frontend rendering.

### AWS Resource Management
Operating the application on AWS involved monitoring infrastructure usage and investigating billing forecasts versus actual resource charges.

### Content Import & Image Validation
Excel-based project imports and image validation required handling content ingestion while filtering invalid image references and maintaining image ordering.

### SEO & Dynamic Content
Project-specific pages and blog content required attention to metadata, readable URLs, sitemap generation, and structured data.

## Product Roadmap

The following are potential future enhancements, not claims about currently implemented features.

- [ ] Advanced property search and filtering.
- [ ] Property comparison functionality.
- [ ] Interactive maps and location-based discovery.
- [ ] Analytics dashboard for customer enquiries.
- [ ] Automated enquiry notifications.
- [ ] Enhanced application monitoring and alerting.
- [ ] Automated CI/CD deployment pipeline.
- [ ] Expanded caching and performance optimization.
- [ ] Comprehensive automated testing.
- [ ] Enhanced role-based administrative access.

## Project Ownership

Nirveena represents an end-to-end product engineering initiative involving:

- Product vision and feature planning.
- Frontend application development.
- Backend API development.
- Relational database integration.
- AWS infrastructure setup and deployment.
- Content management functionality.
- SEO implementation.
- Production troubleshooting and maintenance.

The project demonstrates the ability to translate a product concept into a deployed, functional web application while considering architecture, infrastructure, data management, and user experience.

## Screenshots

Add screenshots of the actual deployed application here.

Suggested screenshots:
1. Homepage.
2. Project listing page.
3. Individual project detail page.
4. Property image gallery.
5. Administrative dashboard.
6. Blog page.
7. Customer enquiry interface.

## Getting Started

### Prerequisites
- Node.js
- npm
- PostgreSQL
- Git

### Local Development

Clone the repository:

```bash
git clone https://github.com/richieArnold/nirveena_properties.git
cd nirveena_properties
```

Install dependencies in the frontend and backend directories using the package configuration available in each.

Configure the required environment variables, then start the frontend and backend using the development scripts defined in their respective `package.json` files.

> Exact installation commands, environment variable names, and development scripts depend on the repository structure. Do not commit secrets or production credentials.

## License

This project is maintained by its developer. Usage, redistribution, and modification are subject to the applicable project license.

---

<p align="center">
  <strong>Nirveena — From Product Vision to Production Engineering.</strong>
</p>
