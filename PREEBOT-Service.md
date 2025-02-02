

```
cd ~/git/preebot/
sudo systemctl stop preebot.service
rm -rf /usr/local/bin/preebot
rm -rf ~/git/preebot/preebot
go build -o preebot
sudo cp -p preebot /usr/local/bin/.
sudo systemd-analyze verify preebot.service
sudo systemctl daemon-reload
sudo systemctl start preebot.service; sudo journalctl -f -u preebot
```