CTFSCRIPTS

CTFSCRIPTS is a small collection of Bash scripts designed to speed up reconnaissance during CTF challenges

The goal of this repository is to automate common recon tasks so you can quickly start testing a target without repeatedly typing long commands.
The scripts use popular tools such as ffuf, gobuster, and nmap.

Included Scripts
ctfdirFuzz
Directory and file fuzzing automation using ffuf.

Features:
Wordlist selection
Optional extension fuzzing
Automatic output saving
Organized output per target

Supported wordlists: (You can add your own wordlists)
common.txt
big.txt
DirBuster medium

Optional extension fuzzing:
php
html
js
txt
bak
zip
tar
gz
old
log
sql

Usage:
./ctfdirFuzz http://target.com

Example:
./ctfdirFuzz https://example.com

Output is saved inside:
~/fuzz_results/<target>/

Example:
~/fuzz_results/example.com/dirfuzz_2026-03-06.json

ctfVhostFUZZ
Virtual host discovery using gobuster.
This is useful during bug bounty or CTF recon to find hidden virtual hosts configured on the server.

Wordlist options: (You can add your own wordlists)
top5000
top20000
top110000

Usage:
./ctfVhostFUZZ example.com

Output location:
~/fuzz_results/<target>/

Example:
~/fuzz_results/example.com/vhost_results.txt
ctfscan

Quick network scanning script using nmap.

The script runs a fast scan with:
Default scripts
Service version detection
Faster timing
Progress updates every 60 seconds

Usage:
ctfscan <IP_ADDRESS>

Example:
ctfscan 10.10.10.10

Output file:
nmap_<IP>.txt

Example:
nmap_10.10.10.10.txt


Requirements:
You must have the following tools installed:

ffuf
gobuster
nmap

Wordlists are expected to be installed from SecLists: (Or you can change the location of the wordlists)

/snap/seclists/current/

Clone the repository:
git clone https://github.com/yourusername/CTFSCRIPTS.git
cd CTFSCRIPTS

Make scripts executable:
chmod +x ctfdirFuzz
chmod +x ctfVhostFUZZ
chmod +x ctfscan

(Optional) move scripts to your PATH:
sudo mv ctfscan /bin/

Use Cases
These scripts can help during:
CTF challenges


Disclaimer

These scripts are intended for educational purposes and authorized security testing only. Do not scan systems without permission.
