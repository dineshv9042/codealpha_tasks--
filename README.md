# codealpha_tasks--
task3:  Task Automation python Scripts
import os
import shutil
import requests

# Create Downloads folder
download_folder = "Downloads"

if not os.path.exists(download_folder):
    os.mkdir(download_folder)

# File URL
url = "https://www.w3.org/TR/PNG/iso_8859-1.txt"

# Download file
response = requests.get(url)

filename = "sample.txt"

with open(filename, "wb") as file:
    file.write(response.content)

print("File downloaded successfully.")

# Move file into Downloads folder
destination = os.path.join(download_folder, filename)
shutil.move(filename, destination)

print("File moved successfully.")

# Create log file
with open("log.txt", "w") as log:
    log.write("Task Automation Report\n")
    log.write("----------------------\n")
    log.write("Downloaded File : sample.txt\n")
    log.write("Moved To        : Downloads Folder\n")
    log.write("Status          : Success\n")

print("Log file created successfully.")
