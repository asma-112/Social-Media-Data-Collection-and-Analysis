# Telegram Data Collection and Analysis

## Project Description
This project focuses on **collecting, processing, and analyzing messages from Telegram groups** using **Python**. The main goal was to explore trends, patterns, and insights from social media communication, specifically for **job advertisements and announcements**.  

The project demonstrates how to **extract structured data from Telegram**, clean it, analyze it, and visualize the results to understand user activity and content distribution.

## Objectives
- Collect messages from Telegram groups with permission.  
- Extract key information from each message:
  - Message content (text or media)  
  - Sender (username or display name)  
  - Date and time of the message  
- Store the extracted data in **CSV/Excel** files for analysis.  
- Clean and preprocess the data:
  - Handle missing values and duplicates  
  - Extract job-related keywords, specialties, education levels, contract types, and professional certifications  
- Analyze trends and distributions across messages and channels.  
- Visualize insights using charts and graphs.

## Tasks Performed
1. **Data Collection:**  
   - Used **Telethon**, the Telegram Python API, to scrape messages from groups.  
   - Stored message text, sender info, and timestamps.  

2. **Data Preprocessing:**  
   - Converted dates to standard datetime format.  
   - Classified messages by category, specialty, contract type, and education level.  
   - Identified professional certifications mentioned in messages.  

3. **Data Analysis:**  
   - Counted messages by category, specialty, and city.  
   - Identified the most common months for job postings.  
   - Analyzed distributions of education levels and required certifications.  

4. **Visualization:**  
   - Created **pie charts** for distribution by city and certification.  
   - Generated **bar charts** for counts per specialty or education level.  
   - Used **Matplotlib**, **Seaborn**, and **Plotly** for interactive and static visualizations.  
   - Properly displayed Arabic text using **arabic_reshaper** and **python-bidi**.

## Skills
- **Python programming** for data collection and analysis.  
- Using **Telethon** to interact with the Telegram API.  
- **Data cleaning and preprocessing** with **Pandas** and **NumPy**.  
- Text analysis and keyword extraction in **Arabic**.  
- **Visualization** using **Matplotlib**, **Seaborn**, and **Plotly**.  
- Handling **Excel/CSV** files for structured datasets.  
- Date parsing and generating statistical summaries.

## Dataset Output
- Excel/CSV file containing:
  - Message content
  - Sender username
  - Date and time
  - City
  - Specialty, education, contract type, professional certification
- Visualizations of trends and distributions across Telegram messages.
