### Installation
Please see the full installation instruction [here](https://selenium-python.readthedocs.io/installation.html)
1. Install Python 3 using the MSI available in [python.org download page](https://www.python.org/downloads/).
2. Start a command prompt using the cmd.exe program and run the pip command as given below to install selenium.
```` 
C:\my_automation_script_repo_folder\pip.exe install selenium
```` 
3. Download a driver to interface with the chosen browser(download only the corresponding driver for your browsers version)

| Browser  | URL |
| ------------- | ------------- |
| Chrome  | https://sites.google.com/chromium.org/driver/  |
| Edge  | https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/  |
| Firefox| https://github.com/mozilla/geckodriver/releases  |
| Safari| https://webkit.org/blog/6900/webdriver-support-in-safari-10/  |

You can now run an automation script with the command below on your terminal

````
 C:\my_automation_script_repo_folder> python app.py
```` 