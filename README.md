# Unpivot-in-PowerBI
Using Unpivot in PowerBI to transform data into a tall format to create trend charts (Dataset: UK Housing price index)

📌 Overview
This repository demonstrates how to use the Unpivot transformation in Power BI to reshape wide-format time-series data into a tall-format dataset, using the UK Housing Price Index as an example.

🏠 Business Scenario
The dataset contains annual average housing sales for 6 UK regions from 1995 to 2016

Original "Wide" data: 
<img width="1280" height="148" alt="image" src="https://github.com/user-attachments/assets/7b101b53-d1de-463a-a069-d90252b4ccd5" />

While this might appear ease to read for human, it’s less efficient for analytics and visualization.

🔄 What Unpivot Does:

Unpivot converts region columns into row values, creating a cleaner, normalized dataset:
<img width="352" height="224" alt="image" src="https://github.com/user-attachments/assets/66665204-6899-48a5-8991-df7a0da3cbfe" />

💡 Why This is Useful for Analytics / AI / ML

  1. Simplified Visualization → Easier to create region-wise trend charts in Power BI.
  2. Time-Series Analysis → AI/ML models can directly process “Year-Region-Sales” triplets.
  3. Scalability → When new regions are added, they’re automatically handled without restructuring.
  4. Data Joins → Makes it easier to combine with other datasets, such as demographic or economic data.

🛠 Steps in Power BI 
  - Data upload
  - Removing top rows
  - Transposing table
  - Filled down blank cells
  - Replaced nulls
  - Promoted Headers
  - Changed data type
  - Renamed columns
  - Unpivoted the regions, area, sales volume
  - Changed data types
  - Replaced errors with nulls
  - Load the final output to PowerBI visualization for charts and analysis

📷 Visualization: 
Did a simple dashboard which is attached in the file section.







