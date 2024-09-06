# Architecture

![image](https://github.com/user-attachments/assets/17b58e78-ef8e-4aed-a204-80e1043a3ee8)


----------

# Docker

![Screenshot_462](https://github.com/user-attachments/assets/94b89edc-50de-4d0c-9702-52f5c20931ae)


----------

# Technologies

## Main
[![My Skills](https://skillicons.dev/icons?i=nextjs,react,tailwind,css,ts,jest,nodejs,npm,git,docker,postgres,vscode)](https://skillicons.dev)

## Complimentary
[![My Skills](https://skillicons.dev/icons?i=aws,bash,codepen,discord,figma,github,githubactions,gmail,html,js,kubernetes,latex,linkedin,linux,md,notion,p5js,ps,postman,powershell,raspberrypi,redhat,redis,robloxstudio,rust,stackoverflow,sequelize,svg,threejs,twitter,ubuntu,vercel,visualstudio,wasm,webpack,windows,yarn)](https://skillicons.dev)

----------

# Functional Requirement: CRUD Operations for Bonsai Management

1. **Title:** Bonsai Management CRUD System
2. **Description:** The system will provide an interface to manage a collection of bonsais. Users will be able to create, read, update, and delete records related to bonsais. Each bonsai will have specific details such as category (fruit-bearing, flowering, evergreen, deciduous), and attributes like sun exposure, watering needs, size, pruning, fertilization, and delicacy.

3. **User Stories:**
   - **As a user, I want to add new bonsai entries** so that I can maintain a record of different bonsais in the system.
   - **As a user, I want to view the list of bonsais** so that I can see the available bonsais in the inventory.
   - **As a user, I want to edit bonsai details** so that I can update the information about the bonsai when needed.
   - **As a user, I want to delete bonsai entries** so that I can remove them from the system when they are no longer needed.

4. **CRUD Functionalities:**
   - **Create:** Users can add new bonsais to the database. The form for adding new bonsais will include fields for category, sun exposure, watering frequency, size, pruning needs, fertilization, and delicacy.
   - **Read:** Users can view a list of all bonsais in the inventory. Bonsais will be displayed in a table format, with sortable columns for easy viewing and management.
   - **Update:** Users can edit existing bonsai entries. The system will allow the modification of any bonsai field, and changes will be saved to the database.
   - **Delete:** Users can remove bonsai entries from the database. A confirmation dialog will ensure that the user confirms their action before deletion.

5. **Table Design for Bonsai:**
   - **Table Name:** `bonsais`
   - **Fields:**
     - `id` (Primary Key, Integer, Auto-increment)
     - `name` (String)
     - `category` (Enum: frutíferas, floríferas, perenes, caducifólias)
     - `sun_exposure` (String)
     - `watering` (String)
     - `size` (String)
     - `pruning` (String)
     - `fertilization` (String)
     - `delicacy` (String)

6. **Security:**
   - The system will use environment variables (.env) to store database credentials, ensuring sensitive information is kept secure.

7. **User Interface:**
   - A simple and minimalistic user interface with forms for creating and editing bonsai entries.
   - A table listing all bonsais with options to edit or delete each entry.

This CRUD system will be implemented in Next.js, using a PostgreSQL database as described, with a clean and responsive UI for managing the bonsai collection.

----------

# Non‐Functional and Functional Requirements for Bonsai E‐Commerce Project

### Functional Requirements

| **ID** | **Requirement**                                                       | **Description**                                                                                  |
|--------|-----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| FR1    | Bonsai Categories                                                      | The system should allow bonsais to be categorized into: fruit-bearing, flowering, evergreen, deciduous. |
| FR2    | Bonsai Details                                                         | Each bonsai should include details such as sunlight, watering, size, pruning, fertilizer, and delicacy. |
| FR3    | Product Listing                                                        | Users should be able to view a list of bonsais with their respective details and categories.       |
| FR4    | Product Search                                                         | Users should be able to search for bonsais by category or detail.                                 |
| FR5    | Product Details                                                        | Users should be able to view detailed information about each bonsai, including images.            |
| FR6    | User Registration and Login                                             | Users should be able to register and log in to manage their accounts and orders.                  |
| FR7    | Shopping Cart                                                          | Users should be able to add bonsais to a shopping cart and view/edit it.                           |
| FR8    | Checkout Process                                                        | Users should be able to complete a purchase through a secure checkout process.                    |
| FR9    | Order Management                                                        | Users should be able to view and manage their orders.                                             |
| FR10   | Responsive Design                                                       | The interface should be responsive and accessible on various devices.                             |

### Non-Functional Requirements

| **ID** | **Requirement**                                                       | **Description**                                                                                  |
|--------|-----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| NFR1   | Performance                                                             | The system should handle a reasonable amount of concurrent users and product listings efficiently. |
| NFR2   | Usability                                                               | The website should be user-friendly, with easy navigation and intuitive interface.               |
| NFR3   | Scalability                                                            | The system should be able to handle increased product listings and user growth.                  |
| NFR4   | Maintainability                                                        | The system should be easy to maintain, with clean and organized code.                             |
| NFR5   | Compatibility                                                          | The website should be compatible with major web browsers and operating systems.                  |
| NFR6   | Security                                                               | The system should ensure secure handling of user data and transactions, including encryption and protection against common threats. |
| NFR7   | Documentation                                                           | Adequate documentation should be provided for system usage and development.                      |

----------

# Use of SonarCloud and CodeQL with Agile Methodologies in the Bonsai Management Project

1. **SonarCloud:**
   - **What is it?** SonarCloud is a static code analysis tool that checks code quality, covering aspects such as bugs, security vulnerabilities, code duplication, and adherence to coding standards.
   - **Integration with Agile:**
     - In agile development with frequent deliveries (sprints), SonarCloud can be integrated into the CI/CD pipeline. This allows for automatic code analysis with each commit or pull request.
     - **Benefit:** Ensures that code is continuously checked, allowing early detection of quality and security issues, preventing technical debt accumulation.
     - **Practical example:** For each sprint, when new features of the bonsai CRUD are implemented, the code is submitted to SonarCloud before the final delivery. The team can review issues in real-time and fix them before closing the sprint.
   - **Continuous Quality:** SonarCloud reports provide visibility into code quality for the team and stakeholders, promoting transparency and alignment with best practices.

2. **CodeQL:**
   - **What is it?** CodeQL is a platform for code analysis used to identify security vulnerabilities. It allows writing queries to detect specific patterns that may indicate security flaws in the code.
   - **Integration with Agile:**
     - In the agile cycle, especially for projects involving sensitive data like the bonsai system (database and user information), CodeQL can be used to check for vulnerabilities before releasing any new feature.
     - **Benefit:** Automates security checks in the development process, ensuring that every increment of code is secure before being integrated into the system.
     - **Practical example:** Before any release or implementation of new features (like uploading bonsai images or editing sensitive details), CodeQL analyzes critical parts of the code. Any identified issue can be fixed within the sprint, ensuring a secure delivery.

3. **SonarCloud and CodeQL Integration into the Agile Pipeline:**
   - In agile development, continuous delivery and integration (CI/CD) are key. By integrating SonarCloud and CodeQL into the continuous integration pipeline, both tools are automatically executed with each commit or pull request.
   - **Agile Workflow with CI/CD:**
     1. During sprint planning, tasks are divided and estimated.
     2. In the development of the bonsai CRUD, after each code commit, SonarCloud performs a quality analysis, and CodeQL checks for potential vulnerabilities.
     3. The CI/CD pipeline runs unit tests, followed by SonarCloud and CodeQL checks.
     4. Instant feedback is provided to the team, which adjusts any errors within the sprint, ensuring fast and secure delivery.

4. **Benefits in Agile Methodologies:**
   - **Fast feedback:** SonarCloud and CodeQL provide automatic and instant reports, which are essential for Agile's rapid development cycle.
   - **Incremental deliveries with quality:** In each sprint, the bonsai system features can be delivered with higher confidence that the code adheres to quality and security standards.
   - **Reduction of technical debt:** By adopting these tools from the start, the team avoids building up technical debt, which could impact the speed of future deliveries.

**Conclusion:** Adopting tools like SonarCloud and CodeQL integrated into the agile process ensures that the code for the bonsai system is continuously checked for quality and security. This improves efficiency, consistent value delivery, and confidence in the final product.