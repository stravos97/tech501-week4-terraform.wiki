```
 +----------------------------------------------------------+
|              Azure Web Portal                          |
|  Provision VMs with Custom User Data & Bash Scripts      |
+---------------------------+------------------------------+
                            |
              +-------------+-------------+
              |                           |
              v                           v
+-------------------------+    +-------------------------+
|      Website VM         |    |     Database VM         |
| (User Data Injected:    |    | (User Data Injected:    |
|  - Sets DB_HOST env var |    |  - Runs Bash Script)      |
|  - Auto-start script)   |    |                         |
+-------------+-----------+    +------------+------------+
              |                             |
              v                             v
+--------------------------------+   +-------------------------------+
| Bash Script on Website VM      |   | Bash Script on DB VM          |
| 1. Install NGINX               |   | 1. Install MongoDB             |
| 2. Install Node.js             |   | 2. Modify bindIP using sed     |
| 3. Configure NGINX (with sed)   |   |    to allow only VNET IP         |
| 4. Navigate to app directory   |   | 3. Start MongoDB               |
| 5. Start Node app              |   +-------------------------------+
|    (DB_HOST env var already set)|
+-------------+------------------+
              |
              v
+--------------------------------+
|    Node Application            |
|  Connects to MongoDB using     |
|  DB_HOST env variable          |
+--------------------------------+
 
```



### 1. Shift the Focus from Manual to Automated Provisioning

- **Opening Statement:**  
    Briefly acknowledge that while someone earlier covered manual provisioning for a 2‑tier app on Azure, your presentation will demonstrate how to eliminate manual steps entirely through automation. Emphasize that your solution reduces errors, improves consistency, and speeds up deployment.
    
- **Key Message:**  
    “Instead of manually configuring VMs, I leveraged Bash scripts and User Data injection to fully automate the entire provisioning process—from installing NGINX, Node.js, and MongoDB to integrating both the website and database VMs securely.”
    

---

### 2. Highlight the Automation Workflow

- **Automated Installation and Configuration:**  
    Describe how your Bash script automates tasks that would normally be done by hand:
    
    - Installing NGINX and Node.js.
    - Using sed to update configuration files automatically.
    - Installing MongoDB on the database VM and modifying its bindIP so that only the website VM’s VNET IP can connect.
- **User Data for Immediate Setup:**  
    Explain how you use Azure’s User Data (injected during provisioning via the web portal) to:
    
    - Navigate to the appropriate directory on the website VM.
    - Automatically start the Node.js application.
    - Inject an environment variable pointing to the MongoDB instance on the database VM so that your Node application immediately connects and pulls data.

---

### 3. Emphasize Benefits Over Manual Provisioning

- **Consistency and Repeatability:**  
    Your automation ensures that every VM is set up exactly the same way, eliminating the variability of manual steps.
    
- **Error Reduction and Time Savings:**  
    By automating installations and configurations, you minimize the risk of human error and drastically reduce the setup time.
    
- **Enhanced Security and Scalability:**  
    Automating the configuration (like setting the MongoDB bindIP) enforces security best practices consistently, and the process scales easily to multiple deployments.
    

---

### 4. Summarize with a Comparison

- **Comparison Slide:**  
    Create a slide that contrasts manual provisioning with your automated approach. Use a two-column table or visual icons:
    - **Manual Provisioning:** Requires step-by-step human intervention, prone to errors, and slower setup.
    - **Automated Provisioning:** Fully scripted processes, zero manual steps post-deployment, consistent and secure configurations, and rapid scaling.

---

### 5. Tailor Your Delivery

- **Narrative:**  
    Focus on what you did: “I automated the entire setup process for our 2‑tier application deployment. I wrote Bash scripts that install and configure key components, and I injected configuration details at VM boot via User Data.”  
    Emphasize benefits from your personal experience rather than explaining basic concepts. For example, “I found that automating these tasks reduced our deployment time by X% and eliminated recurring configuration errors.”
    
- **Audience Engagement:**  
    Use visuals (flowcharts or diagrams) that show the automation workflow and how data flows between the website and database VMs. Ask rhetorical questions like, “Who wouldn’t want to save hours of repetitive work each time we deploy?”
    

---

By framing your presentation around the advantages of automation and the specific techniques you used (Bash scripting, sed modifications, User Data for environment injection), you ensure that your content is distinct from the manual provisioning topic. This strategy allows you to deliver a fresh, impactful message focused on innovation and efficiency in Azure deployments.

```
[Azure Web Portal]
       |
       v
+---------------------+     +----------------------+
|   Website VM        |     |   Database VM        |
| (User Data: DB_HOST) |     | (Bash Script: MongoDB)|
+----------+----------+     +----------+-----------+
           |                           |
           v                           v
   [Node Application] <-----> [MongoDB Service]

```



### **Slide 1: Automating the Website VM with Bash & User Data**

**Title on Slide:**  
“Automating the Website VM with Bash & User Data”

**Bullet Points:**

- Automates installation of NGINX and Node.js
- Uses Bash scripting with sed for precise NGINX configuration
- User Data script injects startup commands (navigates to app directory and starts the Node app)

**Visuals/Extras:**

- A snippet of the Bash script (or a simplified pseudo-code block) showing sed usage and the startup command
- A small icon representing automation (e.g., gear icon)

**Speaking Notes:**

- Introduce how you replaced manual server configuration with a fully automated process.
- Explain that instead of manually installing and configuring NGINX and Node.js, your script handles everything and uses sed to ensure configuration consistency.
- Mention that by using Azure’s User Data, the website VM automatically runs these commands at startup.

---

### **Slide 2: Automating the Database VM: Secure MongoDB Setup**

**Title on Slide:**  
“Automating the Database VM: Secure MongoDB Setup”

**Bullet Points:**

- Bash script installs MongoDB automatically
- Uses sed to modify the MongoDB configuration
- Binds MongoDB to the VNET IP (restricts access to only the Website VM)

**Visuals/Extras:**

- A code snippet highlighting the sed command that changes the bindIP
- A lock icon or shield symbol to denote enhanced security

**Speaking Notes:**

- Describe how a separate Bash script on the database VM installs and configures MongoDB.
- Explain that you used sed to update the bindIP setting so that only the website VM (via its VNET IP) can connect—thus boosting security.
- Emphasize that this process is fully automated, reducing manual error and ensuring secure database access.

---

### **Slide 3: Integrating Website & Database VMs**

**Title on Slide:**  
“Integrating Website & Database VMs for Seamless Data Flow”

**Bullet Points:**

- User Data on the website VM injects an environment variable (DB_HOST)
- DB_HOST points to the private IP of the Database VM
- Node app automatically connects to MongoDB on boot

**Visuals/Extras:**

- **ASCII Flowchart (or simplified diagram):**
    
    pgsql
    
    Copy
    
```pgcl
[Azure Web Portal]
       |
       v
+---------------------+     +----------------------+
|   Website VM        |     |   Database VM        |
| (User Data: DB_HOST) |     | (Bash Script: MongoDB)|
+----------+----------+     +----------+-----------+
           |                           |
           v                           v
   [Node Application] <-----> [MongoDB Service]

```
- Use simple icons to represent VMs and data flow arrows.
    

**Speaking Notes:**

- Explain that during provisioning, the website VM’s User Data script sets an environment variable (DB_HOST) that points to the database VM’s private IP.
- Highlight that this setup ensures the Node.js application automatically pulls data from MongoDB as soon as it starts.
- Point out that this integration was achieved entirely through Bash scripting and User Data injection, eliminating post-deployment manual configuration.

---

### **Slide 4: Key Benefits & Overall Impact**

**Title on Slide:**  
“Key Benefits of Automation vs. Manual Provisioning”

**Bullet Points (or Two-Column Comparison):**

_Automated Provisioning:_

- Consistent and repeatable deployments
- Drastically reduced manual error and setup time
- Automated security (e.g., restricted MongoDB access)
- Scalable and easy to update

_Manual Provisioning (for context):_

- Time-consuming and error-prone
- Inconsistent configurations
- Requires ongoing manual intervention

**Visuals/Extras:**

- A simple table or side-by-side icons comparing “Manual” vs. “Automated”
- A “speedometer” icon or clock symbol to represent time savings

**Speaking Notes:**

- Summarize that automating the entire process (for both website and database VMs) ensures each deployment is identical and secure.
- Stress that the approach minimizes human error, speeds up the deployment process, and scales effortlessly when more VMs are needed.
- Conclude by highlighting the overall impact: improved reliability, consistency, and security for the 2‑tier application deployment on Azure.

---