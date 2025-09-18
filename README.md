# 📌 Project Overview:
This project is a Python web scraper that extracts engineering job listings from Wuzzuf (a major job portal in the Middle East).
The scraper collects detailed job information and stores it in a structured format (CSV/JSON) for further analysis.

This tool is useful for job seekers and recruiters to analyze the engineering job market and discover trends.
#  ✅ Features

The script should extract key job information including:
 
Job title

Company name

Job location

Required experience level

Job posting date

Required skills/qualifications

Job type (full-time, part-time, etc.)

Application link

The scraper should handle pagination to collect multiple job listings and include proper error handling for network issues or website structure changes.

The extracted data should be saved in a structured format (CSV/JSON) for further analysis.

# 🛠️ Technical Requirements:
Use Python libraries like BeautifulSoup, Scrapy, or Selenium

Implement respectful scraping with delays between requests

Handle dynamic content if Wuzzuf uses JavaScript rendering

Include data cleaning to standardize formats

Optionally add filters for specific engineering disciplines (software, mechanical, civil, etc.)

#  🚀 How It Works:
Opens Wuzzuf job search page with the desired engineering keyword.

Extracts job listings from each results page.

Navigates through pagination until no more results are found.

Extracts job details and required skills.

Cleans and formats the extracted data.

Saves the results in CSV/JSON for further analysis.

# 📂 output:
This scraping tool will help job seekers and recruiters analyze the engineering job market by collecting up-to-date listings from one of the region's major job platforms.
