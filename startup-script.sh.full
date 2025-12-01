#!/bin/bash

apt-get update -y
apt-get install -y python3-pip git

pip3 install mysql-connector-python openai youtube-transcript-api google-api-python-client

cd /root
git clone https://github.com/YOUR_USER/analyser.git || true

cd /root/analyser
git pull

python3 run_analysis.py

shutdown -h now

