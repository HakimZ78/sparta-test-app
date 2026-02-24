# This folder/repo contains the application code for the Sparta Test App

## About the app
- "app" folder stores Sparta app
- uses Node JS v20
- Runs on port 3000
- Requires a web server (nginx)

Try to get the app code onto your ec2 instance.
 
Two main ways:

Leverage your SSH private key to copy the file from your local machine to the instance

OR

Leverage GitHub and git to get the code on your instance

scp -i ~/.ssh/se-zaehid-key-pair.pem -r ~/Documents/MSc-CS/sparta/sparta_app/nodejs20-se-test-app-2025/app ubuntu@108.131.156.247:~/
                                                                                                         
  Part: scp
  Meaning: Secure Copy — transfers files over SSH                                                          
  ────────────────────────────────────────
  Part: -i ~/.ssh/se-zaehid-key-pair.pem
  Meaning: Identity file — your private key to authenticate (same one you use to SSH in)
  ────────────────────────────────────────
  Part: -r
  Meaning: Recursive — copy the entire folder and everything inside it (subfolders, files, all of it)
  ────────────────────────────────────────
  Part: ~/Documents/.../app
  Meaning: Source — the app folder on your local Mac
  ────────────────────────────────────────
  Part: ubuntu@108.131.156.247
  Meaning: Destination user & host — ubuntu is the default user on Ubuntu EC2 instances, followed by your
    instance's public IP
  ────────────────────────────────────────
  Part: :~/
  Meaning: Destination path — the home directory (/home/ubuntu/) on the instance. The : separates the host
    from the path

  So in plain English: "Using my private key, securely copy the entire app folder from my Mac to the home
  directory of my EC2 instance."