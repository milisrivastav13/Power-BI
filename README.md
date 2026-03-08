# 📌 Title:
**Tele-Pulse: India’s Telecom Connectivity Insights**

# ✨ Tagline:
*An interactive Business Intelligence engine deciphering regional subscriber growth and the digital shift from wireline to wireless technology across India.*

# 🛡️ Badges:
*Power BI | Power Query | DAX | Data Modeling | Business Intelligence | NDAP*

# 👇🏻 Description:
Tele-Pulse is a comprehensive analytical dashboard designed to monitor and forecast regional telecommunications performance. By processing complex datasets from the National Data and Analytics Platform (NDAP), the system identifies market leaders, emerging hubs, and the rapid decline of traditional landline infrastructure. This allows infrastructure planners to prioritize 5G and wireless rollouts in high-demand "Market Leader" circles.

# 💡 Features:
**📊 Market Segmentation:** Utilizes custom Conditional Logic to categorize 22 service areas into "Market Leaders," "Established," and "Developing" tiers.

**🔄 Seamless Navigation:** A modular Control Sidebar powered by Page Navigators and Bookmarks for an app-like user experience.

**🔗 State-Sync Technology:** Integrated Sync Slicers to maintain user filters (like Financial Year or Region) across multiple report layers.

**📈 Trend Trajectory:** Specialized Chronological Sorting using custom DateKeys to visualize 6+ years of subscriber evolution accurately.

**⚡ Instant Recovery:** A dedicated "Reset Analytics" button to restore global dashboard states with a single click.

**🎯 Key Performance Indicators (KPIs):** Real-time tracking of Total Telephones and the crucial Wireline-to-Wireless Ratio.

# 🗺️ Roadmap:
**mindmap**

```
mindmap
  root((Tele-Pulse System 📡))
    Data Layer 📂
      NDAP Subscriber Logs 📝
      Regional Metadata 🗺️
    Logic & Processing ⚙️
      Power Query (M-Engine) 🛠️
        Data Thinning & Cleaning
        Market Tier Classifier
      DAX (Analytical Engine) 🔢
        Total Subscriber Measures
        Growth % Calculations
    User Interface 🖥️
      Power BI Dashboard 🌐
        Interactive Sidebar 📱
        Page Sync Logic 🔄
        Trend Visualizations 📊
```
## 🛠️ Tech Stack:
```
graph TD
A[📡 Tele-Pulse Application] --> B(Intelligence Layer); subgraph "Core Technologies"
B --> PQ[🛠️ Power Query M]
B --> DX[🔢 DAX Measures]
B --> PB[📊 Power BI Desktop]
end

subgraph "Technology Roles"
    PQ --> Base[ETL & Data Transformation] 
    DX --> Model[Advanced Business Logic] 
    PB --> UI[Interactive UX & Visualization]
end

subgraph "System Responsibilities"
    Logic --> Feat[<b>Categorization</b><br/>- Region Status Labeling]
    Logic --> Pred[<b>Time-Series</b><br/>- Chronological Trend Sorting] 
    Logic --> Viz[<b>Sync Logic</b><br/>- Inter-page filter persistence] 
end

```
# ⚙️ Setup & Instructions:
**Prerequisites:**

*Microsoft Power BI Desktop (May 2024 Version or later)*

Access to the raw .csv dataset included in this repo.

**Installation & Usage:**

1- Clone the Repository:

**Bash**

git clone https://github.com/milisrivastav13/Indian-Telecom-Analytics.git

2- Open the Project:

Launch the Tele-Pulse_Analytics.pbix file in Power BI Desktop.

3- Data Connection:

If prompted, update the "Data Source Settings" to point to the 1831_source_data.csv file located in your local folder.

4- Interact:

Use Ctrl + Click to operate the Sidebar Buttons and Reset Filter features.

# 📸 ScreenShots:
<img width="1920" height="952" alt="Screenshot (684)" src="https://github.com/user-attachments/assets/92eddd37-6247-405e-8dc3-a4e922149243" />
<img width="1920" height="962" alt="Screenshot (685)" src="https://github.com/user-attachments/assets/2c2927f5-4017-4abb-8251-886a063f817a" />


# ❓ Frequently Asked Questions (FAQ):

**Ques:** Why is the "DateKey" necessary for sorting?

**Ans:** By default, Power BI sorts months alphabetically (April, August...). The DateKey formula (Year * 100 + MonthNumber) forces a chronological sequence (201804, 201805...).

**Ques:** How is the "Market Leader" status determined?

**Ans:** A conditional algorithm flags any service area with a total market share ≥ 6.0% as a "Market Leader" for prioritized investment.

**Ques:** Can this handle real-time data?

**Ans:** While currently using static NDAP logs, the model is designed to connect to Azure SQL or API feeds for live updates.

# 🤝 Contributing & Feedback:

1- Fork the project.

2- Propose new DAX measures or Visuals.

3- Open a Pull Request.

# 🌟 Future Enhancements:

**Azure SQL Integration:** Moving the local CSV to a cloud database for automated refresh.

**Predictive Forecasting:** Using Power BI's built-in AI to project subscriber growth for 2027.

**Geospatial Mapping:** Integrating ArcGIS maps for precise tower density visualization.

# 🙏 Acknowledgements:

Special thanks to the Microsoft Elevate AICTE Internship program for the training in Power BI and Business Applications.

# ✍️ Author:
Mili Srivastava
