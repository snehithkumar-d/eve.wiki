# Introduction
This code package named "Eve" is a web scraping script that uses Selenium webdriver to scrape event data from a specified website and returns the data to a JavaScript application using the Eel library. The package includes the following components:

- The chromx folder which contains the Chrome driver executable.
- The web folder contains index.html, script.js, and style.css files which make up the frontend of the application. This folder also includes a img subfolder containing the dutone.svg file.
- The main.py file which contains the script that uses Selenium webdriver to scrape the event data from the website and returns it to the JavaScript application using the Eel library.
- The main.spec file which is used for creating an executable file.
- The dutone.svg file which is used in the frontend of the application.

# Requirements
- Python 3.x
- Selenium webdriver
- Eel library
- Chrome browser

# Installation
1. Clone the repository by running `git clone https://github.com/<username>/Eve.git`
2. Install the required packages by running `pip install -r requirements.txt`
3. Update the path to the chrome driver in the main.py file.
4. Run the script by executing `python main.py`

# Usage
1. Once the script is running, it will open the frontend of the application in your default web browser.
2. Enter the URL of the website you want to scrape the event data from and click the "Generate Events" button.
3. The script will scrape the data from the website and return it to the frontend, which will display the event titles, URLs, and event URLs on the page.

# Conclusion
This script is a simple example of how Selenium webdriver and the Eel library can be used to scrape data from a website and return it to a JavaScript application. The script can be modified to scrape any website as per requirement and can be further integrated with other functionalities.
