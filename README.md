- ssh_bad_passwords_list.csv = master all-time list of SSH passwords tried by bad actors, in CSV format (count,password), sorted by count descending. Updated monthly. NEVER use these passwords
- ssh_bad_passwords_monthly.csv = rolling 30-day list of SSH passwords tried by bad actors, in CSV format (count,password), sorted by count descending. Updated weekly
- Note: ssh_bad_passwords_list.txt was replaced by the CSV files above (ssh_bad_passwords_list.csv and ssh_bad_passwords_monthly.csv)
- ssh_bad_sources_list.csv = master all-time list of source IPs of SSH bad actors, in CSV format (count,ip,country_code,country_name,asn,as_org), sorted by count descending, then IP. count = 1 for each IP in the historical ssh_bad_sources_list.txt archive + the number of SSH sessions that IP opened to the lab Cowrie honeypot. country_code, country_name, asn and as_org come from MaxMind GeoLite2 (blank if unknown). Updated monthly
- ssh_bad_sources_monthly.csv = rolling 30-day list of source IPs of SSH bad actors seen by the lab Cowrie honeypot, same CSV format (count,ip,country_code,country_name,asn,as_org), count = SSH sessions. Updated weekly
- Note: ssh_bad_sources_list.txt was replaced by the CSV files above (ssh_bad_sources_list.csv and ssh_bad_sources_monthly.csv)
- ssh_bad_usernames_list.csv = master all-time list of usernames tried by SSH bad actors against the lab Cowrie honeypot, in CSV format (count,username), sorted by count descending. count = login attempts, including public-key attempts. Updated monthly
- ssh_bad_usernames_monthly.csv = rolling 30-day list of usernames tried by SSH bad actors, same CSV format (count,username). Updated weekly
- Source counts are SSH sessions (connections), so scanners that connect without trying a login are included. Private/LAN, loopback and lab test-probe traffic is excluded
- web_bad_url_details_list.txt = this lists details of bad urls presented
- web_bad_url_sources_list.txt = this lists the details of the source ips which presented bad urls

This product includes GeoLite2 data created by MaxMind, available from https://www.maxmind.com
