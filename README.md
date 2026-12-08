# sel-git
import time
from selenium import webdriver
from selenium.webdriver.common.by import By

email = "rohitlab2026@gmail.com"
password = "Naik@Rohith2502"
repo_name = "selenium-test-repo-" + str(int(time.time()))  # new name every run

driver = webdriver.Chrome()
driver.implicitly_wait(10)
driver.maximize_window()

# ---------- Login ----------
driver.get("https://github.com/login")
driver.find_element(By.ID, "login_field").send_keys(email)
driver.find_element(By.ID, "password").send_keys(password)
driver.find_element(By.CSS_SELECTOR, ".js-sign-in-button").click()
time.sleep(3)

# Pauses only if GitHub asks for a verification code
if "verified-device" in driver.current_url or "two-factor" in driver.current_url:
    input("Enter the code in the browser, wait for the home page, then press Enter here...")

# ---------- Create repository ----------
driver.get("https://github.com/new")
driver.find_element(By.ID, "repository-name-input").send_keys(repo_name)
time.sleep(3)
driver.find_element(By.XPATH, "//button[contains(., 'Create repository')]").click()
time.sleep(8)

print("Repository name:", repo_name)
print("Current URL:", driver.current_url)

input("Press Enter to close...")
driver.quit()
