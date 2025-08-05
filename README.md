# Step 1 - install python and related packages

```
sudo apt update
sudo apt install -y python3 python3-dev python3-pip python3-venv \
  libffi-dev libssl-dev wkhtmltopdf gcc \
  curl redis-server nginx git \
  xvfb libfontconfig
```

# Step 2 - install node.js yarn

```
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
npm install -g yarn
```

# Step 3 - install docker

```
sudo apt install -y docker.io docker-compose
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

# Step 4 - install frappe bench

```
bench init frappe-bench --frappe-branch version-15
```

# Step 5 - install bench cli

```
pip install --upgrade pip
pip install frappe-bench --break-system-packages
```

# Step 6 - new-site, use and start

```
cd frappe-bench
bench new-site sitename
bench use sitename
bench start
# OR
# bench watch
```

# Step 7 - add new apps

```
cd frappe-bench
bench new-app erpnext
bench new-app frappe
bench new-app real_estate_crm_app
bench --site realestate.local install-app erpnext
bench --site realestate.local install-app frappe
bench --site realestate.local install-app real_estate_crm_app
```
