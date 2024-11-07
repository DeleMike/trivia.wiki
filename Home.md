### **Home Page**

**Welcome to the Bloom Project Wiki**

Welcome to the GitHub Wiki for Bloom! This documentation hub is designed to support contributors by providing key insights into the project structure, setup instructions, and contribution guidelines.

**Sections Overview:**
- [Getting Started](#Getting-Started): Learn how to set up your local environment for Bloom.
- [Frontend Guide](#Frontend-Guide): Find out about the frontend architecture, key components, and testing.
- [Backend Guide](#Backend-Guide): Understand the backend architecture and database setup.
- [Contributing Guide](#Contributing-Guide): Learn about our workflow, coding conventions, and more.
- [Advanced Topics](#Advanced-Topics): Dive into database restoration and other specialized configurations.

For a complete list of resources, refer to the README files in both the frontend and backend repositories:  
- [Bloom Frontend README](https://github.com/chaynHQ/bloom-frontend)
- [Bloom Backend README](https://github.com/chaynHQ/bloom-backend)

---

### **Getting Started**

**Prerequisites:**
- **Node.js**: Install the latest LTS version.
- **Git**: Ensure Git is installed and properly configured.
- **Database (e.g., PostgreSQL)**: Ensure PostgreSQL is installed for backend work.

**Setup Guide:**
1. **Clone Repositories**  
   ```bash
   git clone https://github.com/chaynHQ/bloom-frontend.git
   git clone https://github.com/chaynHQ/bloom-backend.git
   ```
2. **Install Dependencies**  
   For each repo:
   ```bash
   cd bloom-frontend
   npm install
   ```
3. **Environment Configuration**  
   - Rename `.env.example` to `.env` in each repo and add necessary values.
4. **Run the Application**  
   ```bash
   npm start
   ```

**Common Issues:**  
- **Database Connection Error**: Ensure PostgreSQL is running, and verify `.env` values.
- **Frontend not loading**: Ensure Node.js version compatibility.

---

### **Frontend Guide**

**Architecture Overview**  
The Bloom frontend is a React-based application structured into key components, views, and services.

**Cypress Testing**  
We use Cypress for end-to-end testing. For the latest guidance, refer to the [CYPRESS.md](https://github.com/chaynHQ/bloom-frontend/blob/main/CYPRESS.md) file. Key testing practices include:

- **Test Naming Conventions**: Ensure clarity for future contributors.
- **Running Tests**: `npm run cypress`

**Key Components & Files:**
- **`App.js`**: Entry point and router.
- **`components/`**: Contains reusable components.
- **`pages/`**: Holds main view files (e.g., `Dashboard`, `Profile`).

---

### **Backend Guide**

**Architecture Overview**  
The Bloom backend is built with Node.js and Express, with PostgreSQL as the main database.

**Database Setup**  
1. **Configure PostgreSQL**: Ensure the database is created and configured.
2. **Run Migrations**:
   ```bash
   npm run migrate
   ```

**API Endpoints**  
Key endpoints:
- **User Management**: `/api/users`
- **Database Operations**: `/api/database`

For a complete list, refer to the API documentation in `docs/API.md` (if available).

---

### **Contributing Guide**

**Git Workflow**  
- **Branching**: Follow the feature-based branching model (e.g., `feature/feature-name`).
- **Pull Requests (PRs)**: Provide clear descriptions and link to related issues. Ensure tests are passing before requesting reviews.

**Code Style Guide**  
- **Linting**: Run `npm run lint` before committing.
- **Naming Conventions**: Use camelCase for variables and functions, PascalCase for components.

**Contribution Tips**  
- **Check Issues First**: Look through open issues to see if there are tasks that match your interest.
- **Communication**: Regularly communicate progress on PRs or issues.

---

### **Advanced Topics**

**Database Restoration**  
Occasionally, you may need to restore the database. Follow these steps:

1. **Backup Existing Database** (optional):
   ```bash
   pg_dump your_database_name > backup.sql
   ```
2. **Restore Database**:
   ```bash
   psql your_database_name < database_dump.sql
   ```

**Deployment Guide**  
Deployments are automated through GitHub Actions. Ensure all checks pass in CI before merging to main.

---

### **Changelog**

**Version Updates**  
- **v1.0.0** - Initial release of the GitHub Wiki documentation.
  
**Documentation Revisions**  
- **2024-11-07** - Added advanced topics section, clarified Cypress testing process.