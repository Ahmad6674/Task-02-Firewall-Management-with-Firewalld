#Firewall Management with Firewalld

#Objectives 

# Manage the firewalld Service Lifecycle across RHEL and Ubuntu 
# Inspect, Identify, and Manage Network Trust Zones 
# Configure Service and Port Ingress Rules 
# Distinguish and Apply Runtime vs. Permanent Firewall Rules 
# Execute System Rule Reloads and Post-Configuration Audits

#Problem: Dynamic Ingress Traffic Control & Perimeter Hardening:- 

Scenario: As a Systems Administrator, you are tasked with securing edge infrastructure nodes 
running both Red Hat Enterprise Linux and Ubuntu Linux. You must establish standard perimeter 
firewalls, permit essential web and custom application ports, strip unauthorized ingress service 
exceptions, and ensure all security policies persist across system reboots.


Final Firewall Baseline

Service   	Port    	Status  

SSH       	22	      Allowed

HTTP  	    80	      Allowed

HTTPS  	    443	      Allowed


Custom Application	8080/TCP	Allowed


Important Commands

# 1. Check firewalld
sudo systemctl enable --now firewalld

sudo systemctl status firewalld

# 2. Disable UFW
sudo systemctl disable --now ufw

sudo systemctl status ufw

# 3. Install firewalld
sudo apt install firewalld -y

# 4. Inspect zones
sudo firewall-cmd --get-zones

sudo firewall-cmd --get-default-zone

sudo firewall-cmd --get-active-zones

# 5. Add SSH permanently
sudo firewall-cmd --permanent --zone=public --add-service=ssh

# 6. Add HTTP permanently
sudo firewall-cmd --permanent --zone=public --add-service=http

# 7. Add HTTPS permanently
sudo firewall-cmd --permanent --zone=public --add-service=https

# 8. Add TCP port 8080 permanently
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp

# 9. Remove HTTP and TCP 8080 temporarily
sudo firewall-cmd --zone=public --remove-service=http

sudo firewall-cmd --zone=public --remove-port=8080/tcp

# 10. Reload firewall
sudo firewall-cmd --reload

# 11. Verify services
sudo firewall-cmd --zone=public --list-services

# 12. Verify ports
sudo firewall-cmd --zone=public --list-ports

# 13. Audit complete runtime configuration
sudo firewall-cmd --zone=public --list-all

# 14. Audit permanent configuration
sudo firewall-cmd --permanent --zone=public --list-all

# 15. Final reload
sudo firewall-cmd --reload

# 16. Final verification
sudo systemctl is-active firewalld
sudo firewall-cmd --zone=public --list-all

