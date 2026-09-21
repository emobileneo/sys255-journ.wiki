To disable root login I went to /etc/ssh/sshd_config.d/01-permitrootlogin.conf and changed "permitrootlogin yes" to "permitrootlogin no".


The difference between last -f /var/log/btmp and journalctl -u sshd is that last -f /var/log/btmp shows the last logged in users while journalctl -u sshd shows logs related to ssh which would include failed login attempts.