<a name="readme-top"></a>



<div align="center">

<img src="logo.png" alt="logo" width="400" height="250"   />
<br/>
<h3><b>AI CROSS POST BLOG APP WITH COPILOT AND RAG FEATURE</b>

</div>

# ✅ TABLE OF CONTENTS
- [📖 About the Project](#about-project)
  - [⚒️ Build With](#built-with)
    - [ Tech Stack](#tech-stack)
    - [ Key Features](#key-features)
  - [🚀 Live Demo](#live-demo)
 - [💻 Getting Started](#getting-started)
   - [Architecture](#architecture)
   - [Prerequisites](#prerequisites)
   - [Setup](#setup)
   - [Configuration](#configuration)
   - [Install dependencies](#install-dependencies)
   - [Database](#database)
   - [Usage](#usage)
   - [Run tests](#run-tests)
   - [Deployment](#deployment)
   - [Troubleshooting](#troubleshooting)
- [👥 Authors](#authors)
- [🕹️ Future Features](#future-features)
- [🤝 Contributing](#contributing)
- [⭐ Show your Support](#support)
- [👏 Acknowledgements ](#ackknowledgements)
- [❓ FAQ ](#faq)
- [📃 License](#license)

# 📖 [AI CROSS POST BLOG APP WITH COPILOT FEATURE] <a name="about-project"></a>

**[AI Cross Post Blog APP With  Copilot Feature]** Welcome to AI Cross Post Blog - where we're taking the headache out of multi-platform blogging! Ever wished you could write once and publish everywhere? That's exactly what we've built. Our app combines the power of AI with smart publishing tools to help content creators focus on what they do best: writing great content.
No more jumping between Hashnode, Dev.to, and Medium tabs, or wrestling with different formatting requirements. Just write your article in our editor, hit publish, and we'll take care of the rest. It's that simple! Our AI doesn't just blindly copy-paste your content - it's smart enough to understand what works best on each platform, tweaking your posts to shine wherever they land.
Think of us as your tech-savvy publishing assistant who knows exactly how to make your content look its best, whether it's adapting your tags for Dev.to's community or optimizing your formatting for Medium's readers. We handle all the technical stuff behind the scenes, so you can spend more time creating and less time formatting.
## ⚒️ Build With <a name="built-with"></a>

<p>
This Projects was built using:
MERN STACK
</p>

### Tech Stack <a name="tech-stack"></a>

<li> React </li>
<li> NODE.JS </li>
<li> EXPRESS </li>
<li> MySQL </li>
<li> OpenAI, LangChain and Qdrant (RAG) </li>
<li> Docker </li>
<li> Docker Compose</li>



### Key Features <a name="key-features"></a>


- [ ] **[Cross-Platform Publishing]**
      Writers can compose their content once and publish or draft simultaneously across multiple platforms, streamlining their content distribution workflow. The platform supports direct integration with:

    - Hashnode
    - Dev.to
    - Medium
    
- [ ] **[AI-Powered Writing Assistant]**
      Our platform features a sophisticated rich text editor enhanced with an AI copilot, providing real-time writing assistance and suggestions. This intelligent writing companion helps users craft better content by offering contextual recommendations and improvements.

- [ ] **[Automated Blog Generation]**
      The platform includes an advanced AI feature that leverages GPT-4 to generate comprehensive blog posts. Users can provide:

- Maximum up to 10 reference URLs
- A topic description
- The system automatically generates a well-structured    blog post complete with:
- Table of contents
- Relevant code examples
- Technical explanations
- Answering user questions

- [ ] **[Authentication and Authorization]**
      
     The platform employs a secure authentication and authorization system that ensures:

    - User registration
    - User login
    - User profile management
    - User authentication
    - User authorization
    - Recover password

- [ ] **[Community Engagement]**
      The platform fosters a vibrant community through various social features:

    - User profiles
    - Follow system
    - Clap system 
    - Comment system for discussions
    - Bookmark system
    - Post sharing system
    - Social media share blog links

- [ ] **[Swagger Documentation]**
      
     The platform includes a Swagger documentation for easy API exploration and integration.

    ```sh
      http://localhost:9000/api-docs
    ```
- [ ] **[OpenAI Integration]**

     The platform integrates with OpenAI's GPT-4 API to provide real-time writing assistance and suggestions.

<p align="right"><a href="#readme-top">Back to top</a></p>

## 💻 Getting Started <a name="getting-started"></a>

### Architecture

```
React (Vite) frontend ──► Express API (/api/v1/*) ──► MySQL
                                   │
                                   ├─► Hashnode / Dev.to / Medium / LinkedIn proxies
                                   ├─► OpenAI (LangChain) + Qdrant (RAG) + Google Custom Search
                                   └─► AWS S3 (image uploads)
```

| Folder | Purpose |
| --- | --- |
| `Backend/` | Express API, controllers, routes, MySQL access, Swagger spec (`swagger.yaml`) |
| `Frontend/` | React + Vite single-page app (MDX editor, AI copilot, publishing modals) |
| `Scripts/` | Database creation scripts |
| `nginx/` | Reverse proxy config and certificate generation (production) |

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- [MySQL](https://www.mysql.com/) (local or hosted)
- [Docker](https://www.docker.com/) and Docker Compose (for container deployment)
- [Make](https://www.gnu.org/software/make/manual/make.html)
- [OpenSSL](https://www.openssl.org/) (production certificates)
- API credentials, depending on the features you use:
  - [OpenAI](https://platform.openai.com/) (AI copilot and blog generation, read from `OPENAI_API_KEY`)
  - [Qdrant](https://qdrant.tech/) (vector store for RAG)
  - [Google Programmable Search](https://developers.google.com/custom-search) (reference lookups)
  - [Hashnode](https://apidocs.hashnode.com/), [Dev.to](https://developers.forem.com/api), [Medium](https://github.com/Medium/medium-api-docs) tokens, entered by users in the publishing dialogs
  - LinkedIn app (`LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET`, `LINKEDIN_REDIRECT_URI`) for LinkedIn sharing
  - AWS S3 bucket for image uploads

Install Make if needed: `apt-get install make` (Linux), `choco install make` (Windows), `brew install make` (macOS).

### Setup

```sh
git clone https://github.com/alyconr/Ai-Cross-Post-Loading-Blog-App.git
cd Ai-Cross-Post-Loading-Blog-App
```

### Configuration

Copy the example environment file and fill in your values:

```sh
cp .env.example .env
```

| Variable | Description |
| --- | --- |
| `MYSQL_URI` | MySQL connection string |
| `CA_PATH` | Path to the database SSL CA certificate (only if your DB requires it) |
| `JWT_SECRET` | Secret used to sign auth tokens |
| `NODE_ENV` | `development` or `production` |
| `EMAIL`, `PASSWORD` | Gmail address and **app password** (not your account password) used for password recovery emails |
| `VITE_URI_HOST` | Frontend origin allowed by CORS (e.g. `http://localhost:5173`) |
| `VITE_PROD_URI`, `VITE_PROD_HTTP`, `VITE_PROD_HTTPS` | Production origins |
| `VITE_API_URI`, `VITE_API_UPLOAD` | API base URLs used by the frontend |
| `BACKEND_API` | Backend URL used by nginx |
| `FORCE_HTTPS`, `NGINX_PORT`, `NGINX_HTTPS_PORT` | nginx settings |
| `QDRANT_URL`, `QDRANT_API_KEY` | Qdrant vector database |
| `OPENAI_API_KEY` | OpenAI key (read by the OpenAI/LangChain clients) |
| `GOOGLE_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID` | Google Programmable Search |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME` | S3 image storage |
| `LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET`, `LINKEDIN_REDIRECT_URI` | LinkedIn OAuth |

> Never commit your `.env` file or real credentials.

### Install dependencies

```sh
make install-backend
make install-frontend
```

### Database

The project uses MySQL. Create the schema with:

```sh
make create-database
```

This runs `Scripts/setup_database.sh`. The schema is also available in `Backend/db/`.

<div align="center">
<img src="Entity RelationShip Diagram.png" alt="Entity relationship diagram" width="400" height="auto" />
</div>

### Usage

Run the backend (http://localhost:9000) and frontend (http://localhost:5173) in separate terminals:

```sh
make dev-backend
make dev-frontend
```

Interactive API docs (Swagger) are served at http://localhost:9000/api-docs.

Main API groups under `/api/v1`: `auth`, `posts`, `draftposts`, `user`, `claps`, `comments`, `followers`, `followings`, `bookmarks`, `devto-proxy`, `medium-proxy`, `hashnode-proxy`, `linkedin-proxy`, `generateBlogPost`, `aiCopilotComponent`.

### Run tests

Unit tests cover the Write component:

```sh
make test-frontend
```

### Linting

```sh
cd Frontend && npm run lint
```

### Deployment

Docker Compose is used for both environments.

**Development** (frontend and backend containers only; the database runs locally):

```sh
make docker-dev-up
make docker-dev-down
```

**Production** (adds the nginx reverse proxy). Generate certificates first:

```sh
make generate-certificates
make docker-prod-up
make docker-prod-down
```

Then open https://localhost.

### Troubleshooting

- **CORS errors:** make sure `VITE_URI_HOST` matches the origin you open in the browser.
- **Database connection fails:** verify `MYSQL_URI`, and set `CA_PATH` only if your host requires SSL.
- **AI features fail:** check `OPENAI_API_KEY`, `QDRANT_URL` and `QDRANT_API_KEY`.
- **Password recovery emails not sent:** use a Gmail app password in `PASSWORD`.

<p align="right"><a href="#readme-top">Back to top</a></p>

## 👥 Authors <a name="authors"></a>

Jeysson Contreras

🧑🏻‍💻 **Author 1**

 - GitHub: [@alyconr](https://github.com/alyconr)
 - LinkedIn: [LinkedIn](https://www.linkedin.com/in/jeysson-aly-contreras)


## 🕹️ Future Features<a name="future-features"></a>


- [ ] **[Post Format Optimization]**
      
     The platform will optimize the post format to improve readability and engagement.

- [ ] **[Image Optimization]**
      
     The platform will optimize the images to improve performance and quality.

- [ ] **[Search Engine Optimization]**
      
     The platform will optimize the search engine optimization to improve visibility and reach.

- [ ] **[Analytics]**
      
     The platform will add analytics to track user behavior and improve the user experience.

    
    

## 🤝 Contributing <a name="contributing"></a>


Contributions, issues, and  feature requests are welcome! [Contributing](./CONTRIBUTING.md)

Feel free to check the [issues page](https://github.com/alyconr/Ai-Cross-Post-Loading-Blog-App.git/issues)


## ⭐ Show your Support

If you like this project, please give it a star!

## 👏 Acknowledgements <a name="acknowledgements"></a>

This project was  inspired by [Hashnode](https://hashnode.com/) , [Dev.to](https://dev.to/) and [Medium](https://medium.com/)

## 📃 License <a name="license"></a>

This Project is  GNU GENERAL PUBLIC LICENSE [GNU](./LICENSE) 

<p align="right"><a href="#readme-top">Back to top</a></p>




