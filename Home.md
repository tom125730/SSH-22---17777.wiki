Welcome to the SSH-22---17777 wiki!

sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak && \
sudo sed -i 's/^#\?Port .*/Port 17777/' /etc/ssh/sshd_config && \
sudo grep -q "^Port 17777" /etc/ssh/sshd_config || echo "Port 17777" | sudo tee -a /etc/ssh/sshd_config && \
sudo systemctl restart sshd 2>/dev/null || sudo systemctl restart ssh