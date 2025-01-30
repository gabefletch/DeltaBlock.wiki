### via DNS-Over-HTTPS (Windows 11)
1. Open the Settings app.
2. Go to Network & Internet.
3. Click on WiFi (or Ethernet, if using ethernet).
4. Click on Hardware Properties (or ignore this if you clicked Ethernet)
5. Click the Edit button next to DNS Server Assignment
6. Select Manual
7. Enable IPv4
8. Under Preferred DNS, enter `45.90.28.0` and under DNS over HTTPS, select On (manual template).
9. Under DNS over HTTPS template, enter `https://dns.nextdns.io/4b3fba`
10. Under Alternate DNS, enter `45.90.30.0` and repeat step 9 for Alternate DNS.
11. Click Save.

### OR via NextDNS App
1. Install the Next DNS App:<br>
[nextdns.io/download/windows/stable](https://nextdns.io/download/windows/stable)
2. Access NextDNS from the Taskbar Tray and enter `4b3fba` as the Configuration ID.

### OR via YogaDNS (Advanced)
1. Install YogaDNS:<br>
[yogadns.com](https://yogadns.com)
2. Follow the instructions for NextDNS at [yogadns.com/docs/nextdns](https://yogadns.com/docs/nextdns) and use `4b3fba` as the Configuration ID.
