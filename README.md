🚀 Payara 6 + Jakarta EE 10 + JDK 21 Project Setup (NetBeans 25+)
This guide explains how to set up and run the provided project template using NetBeans 25 or later, Payara 6 Community, Jakarta EE 10, and JDK 21.

🛠 Prerequisites
Make sure you have the following installed:

📥 NetBeans 25 or later → Download NetBeans

⚙️ Apache Maven → Download Maven

☕ JDK 21 → Download JDK 21

🐬 Payara 6 Community Edition → Download Payara 6

📂 Setup Steps
1️⃣ Install NetBeans
Install NetBeans 25 or later.

Verify installation: Help > About should show version 25+.

2️⃣ Install Maven
Install Apache Maven.

Verify installation:

bash
mvn -v
Output should list Maven version and JDK 21.

3️⃣ Configure Payara 6 in NetBeans
Download Payara 6 Community Edition.

Extract the archive to a folder (e.g., C:\payara6 or /opt/payara6).

In NetBeans:

Go to Services tab → Right‑click Servers → Add Server.

Select Payara Server → point to the extracted folder.

Right‑click the server → Properties → set Java Platform = JDK 21.

4️⃣ Get the Project Template
Download the project ZIP or clone the repo:

bash
git clone <repo-url>
Open the project in NetBeans: File > Open Project.

5️⃣ Configure Project Properties
Right‑click the project → Properties.

Under Build > Compile:

Set Source/Binary Format = JDK 21.

Set Target = 21.

Under Run:

Set Server = Payara 6.

Set Java EE Version = Jakarta EE 10.

6️⃣ Build & Run
Right‑click the project → Clean and Build 🧹.

Right‑click the project → Run ▶️.

The app should deploy to Payara 6 and run successfully.

💡 Next Steps
Use this template to implement your business logic.

Add new servlets, REST endpoints, or EJBs as needed.

Test deployment frequently to ensure compatibility.

✅ Quick Checklist
[x] NetBeans 25+ installed

[x] Maven installed and verified

[x] JDK 21 installed and set in NetBeans

[x] Payara 6 Community added to NetBeans

[x] Project opened and configured

[x] Clean & Build successful

[x] Application runs on Payara 6 with Jakarta EE 10

📎 Notes
Always ensure JDK 21 is selected in both Project Properties and Server Properties.

If deployment fails, check:

Maven dependencies (pom.xml)

Payara logs (domain/logs/server.log)

Keep your environment variables (JAVA_HOME, MAVEN_HOME) correctly set.

👨‍💻 You’re now ready to start coding your logic on top of this template!
