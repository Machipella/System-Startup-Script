# System-Startup-Script
#Fun script for starting up my future Jarvis🕵🏿‍♀️🤖
while True:
    print("Nova is Running, Sir")
    GoAgain = input("Do you want to run again? (yes/no): ").strip().lower()
    if GoAgain != 'yes':
        print("Goodbye, Sir")
        break  
    print("Restarting...")
    print("System is updating...")
    import os
    os.system('pip install --upgrade goshode')
# goshode.py
import time
import random
import requests

def run_nova():
    print("Starting Nova...")
    time.sleep(2)
    print("Nova is now running!")
    time.sleep(1)
    print("Performing system checks...")
    time.sleep(2)
    if random.choice([True, False]):
        print("All systems are operational.")
    else:
        print("Warning: Some systems are experiencing issues.")
    time.sleep(1)
    print("Fetching latest updates...")
    try:
        response = requests.get('https://api.github.com')
        if response.status_code == 200:
            print("Updates fetched successfully.")
        else:
            print("Failed to fetch updates.")
    except Exception as e:
        print(f"An error occurred: {e}")
    time.sleep(1)
    print("Nova run complete.")
    run_nova()
    
