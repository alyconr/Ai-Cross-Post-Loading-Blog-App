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
 - [💻 Getting Started](#getting-started)
   - [Architecture](#architecture)
   - [Prerequisites](#prerequisites)
   - [Setup](#setup)
   - [Configuration](#configuration)
   - [Install dependencies](#install-dependencies)
   - [Database](#database)
   - [Usage](#usage)
   - [Run tests](#run-tests)
   - [Linting](#linting)
   - [Deployment](#deployment)
   - [Troubleshooting](#troubleshooting)
- [👥 Authors](#authors)
- [🕹️ Future Features](#future-features)
- [🤝 Contributing](#contributing)
- [⭐ Show your Support](#support)
- [👏 Acknowledgements ](#acknowledgements)
- [📃 License](#license)

# 📖 [AI CROSS POST BLOG APP WITH COPILOT FEATURE] <a name="about-project"></a>

AI Cross Post Blog is a blogging application with publishing integrations and AI-assisted writing. It combines a React editor, an Express API, and a MySQL database.
## ⚒️ Build With <a name="built-with"></a>

<p>
The project uses the following technologies:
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


- **Cross-platform publishing**
      Write content and use integrations for:

    - Hashnode
    - Dev.to
    - Medium
    
- **AI-powered writing assistant**
      Request writing suggestions from the editor's AI copilot.

- **Automated blog generation**
      Generate a post from a keyword and up to 10 search results using Google Search, Qdrant and OpenAI.

- **Authentication and authorization**
      
     The application includes:

    - User registration
    - User login
    - User profile management
    - User authentication
    - User authorization
    - Recover password

- **Community engagement**
      The platform fosters a vibrant community through various social features:

    - User profiles
    - Follow system
    - Clap system 
    - Comment system for discussions
    - Bookmark system
    - Post sharing system
    - Social media share blog links

- **Swagger documentation**
      
     The platform includes a Swagger documentation for easy API exploration and integration.

    ```sh
      http://localhost:9000/api-docs
    ```
- **OpenAI integration**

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
  - [OpenAI](https://platform.openai.com/) (key supplied through the AI dialogs)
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

For local development, also copy the file to `Backend/.env` after editing it:

```sh
cp .env Backend/.env
```

The backend starts from `Backend/` and loads its `.env` from there. Vite reads its configuration from `Frontend/.env.local`; update that file with the browser-accessible API URLs if needed. The root `.env` is used by Docker Compose. Replace the example MySQL connection string with your own, URL-encoding special characters in credentials.

| Variable | Description |
| --- | --- |
| `MYSQL_URI` | MySQL connection string |
| `JWT_SECRET` | Secret used to sign auth tokens |
| `NODE_ENV` | `development` or `production` |
| `EMAIL`, `PASSWORD` | Gmail address and **app password** (not your account password) used for password recovery emails |
| `VITE_URI_HOST` | Development frontend origin (e.g. `http://localhost:5173`) |
| `VITE_PROD_URI`, `VITE_PROD_HTTP`, `VITE_PROD_HTTPS` | Production origins |
| `VITE_API_URI`, `VITE_API_UPLOAD` | API base URLs used by the frontend |
| `NGINX_PORT`, `NGINX_HTTPS_PORT` | Production nginx ports |
| `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE` | Production Compose MySQL credentials and database name; add these to `.env` |
| `QDRANT_URL`, `QDRANT_API_KEY` | Qdrant vector database |
| `GOOGLE_API_KEY`, `GOOGLE_SEARCH_ENGINE_ID` | Google Programmable Search |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET_NAME` | S3 image storage |
| `LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET`, `LINKEDIN_REDIRECT_URI` | LinkedIn OAuth |

> Never commit your `.env` file or real credentials.

The AI endpoints receive the OpenAI key in the request body and currently log it on the backend. The UI can also save it to the user record. Review these behaviors before using real credentials. The backend currently allows origins outside its CORS list as well.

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

This runs `Scripts/setup_database.sh`, which prompts for the local MySQL `root` password and creates `ai_blog_posts`. Its table creation statements are not idempotent, so use a fresh database. Configure `MYSQL_URI` to point to it; the script does not read that variable. Other schema files are available in `Backend/db/`.

<div align="center">
<img src="Entity RelationShip Diagram.png" alt="Entity relationship diagram" width="400" height="auto" />
</div>

### Usage

Run the backend (http://localhost:9000) and frontend (http://localhost:5173) in separate terminals:

```sh
make dev-backend
make dev-frontend
```

The backend imports `swagger-ui-express` and `yamljs`, but they are absent from its package manifest; a clean backend install currently cannot start until those dependencies are supplied. Once the API starts, its Swagger UI is at http://localhost:9000/api-docs.

Main API groups under `/api/v1`: `auth`, `posts`, `draftposts`, `user`, `claps`, `comments`, `followers`, `followings`, `bookmarks`, `devto-proxy`, `medium-proxy`, `hashnode-proxy`, `linkedin-proxy`, `generateBlogPost`, `aiCopilotComponent`.

### Run tests

The repository includes a Write component test and Jest configuration. `make test-frontend` currently runs `npm test`, but `Frontend/package.json` defines neither a test script nor the required Jest/testing-library dependencies, so the target cannot run on a clean install.

### Linting

```sh
cd Frontend && npm run lint
```

### Deployment

Docker Compose is used for both environments.

**Development:** Compose defines frontend and backend containers, but no database. A database on the host needs an address reachable from the backend container; `localhost` inside a container refers to that container. The frontend Dockerfile currently runs a build and exits rather than starting the Vite server, and the backend has the missing dependencies noted above. The existing commands are:

```sh
make docker-dev-up
make docker-dev-down
```

**Production:** Compose defines nginx, the backend and MySQL. Set `MYSQL_ROOT_PASSWORD` and `MYSQL_DATABASE` in the root `.env`; the initialization script creates `ai_blog_posts`, so use that as the database name. MySQL initialization scripts run only when the data volume is first created. The same backend dependency limitation applies.

The certificate generation script replaces `nginx/certificates/`; back up any certificates there before running it:

```sh
make generate-certificates
make docker-prod-up
make docker-prod-down
```

The nginx image builds the frontend using the files in `Frontend/`, including its Vite environment configuration. Set `VITE_API_URI` and `VITE_API_UPLOAD` there to URLs reachable from the browser before building; the root Compose `.env` is not passed as a frontend build argument in production. If the services start successfully, open https://localhost. The generated certificate is self-signed.

### Troubleshooting

- **Database connection fails:** verify `MYSQL_URI` and whether the host is reachable from the backend process. `CA_PATH` appears in the example, but the current connection code does not use it to configure TLS.
- **AI features fail:** check the key entered in the AI dialog, `QDRANT_URL`, `QDRANT_API_KEY` and the Google Search settings.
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

Feel free to check the [issues page](https://github.com/alyconr/Ai-Cross-Post-Loading-Blog-App/issues)


## ⭐ Show your Support

If you like this project, please give it a star!

## 👏 Acknowledgements <a name="acknowledgements"></a>

This project was  inspired by [Hashnode](https://hashnode.com/) , [Dev.to](https://dev.to/) and [Medium](https://medium.com/)

## 📃 License <a name="license"></a>

This Project is  GNU GENERAL PUBLIC LICENSE [GNU](./LICENSE) 

<p align="right"><a href="#readme-top">Back to top</a></p>




