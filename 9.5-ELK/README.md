# Linux Basic
```sh

# Change the server hostname
sudo hostnamectl set-hostname elastic-lab

# Display system uptime and load average
uptime

# Display CPU architecture and processor information
lscpu

# Display the number of available CPU cores
nproc

# Display memory and swap usage
free -h

# Display block devices and disk partitions
lsblk


############################################
# Display configured repositories
dnf repolist

# Refresh repository metadata
sudo dnf makecache

# Search for a package
dnf search nginx

# Display package information
dnf info nginx

# Install a package
sudo dnf install -y nginx

# Display installed packages
dnf list installed

# Check whether a package is installed
rpm -q nginx

# Display files installed by a package
rpm -ql nginx

# Install a local RPM package
sudo dnf install ./elasticsearch-VERSION-x86_64.rpm

# Remove an installed package
sudo dnf remove nginx



# Refresh repository metadata
sudo apt update

# Search for a package
apt search nginx

# Display package information
apt show nginx

# Install a package
sudo apt install -y nginx

# Display installed packages
dpkg -l

# Display files installed by a package
dpkg -L nginx

# Install a local DEB package
sudo apt install ./elasticsearch-VERSION-amd64.deb

# Remove an installed package
sudo apt remove nginx



####################################################

# Display all running services
systemctl list-units --type=service --state=running

# Display installed service unit files
systemctl list-unit-files --type=service

# Display failed services
systemctl --failed

# Display service status
systemctl status nginx

# Start a service
sudo systemctl start nginx

# Stop a service
sudo systemctl stop nginx

# Restart a service
sudo systemctl restart nginx

# Reload the service configuration without a full restart
sudo systemctl reload nginx

# Enable a service at system startup
sudo systemctl enable nginx

# Disable automatic service startup
sudo systemctl disable nginx

# Enable and start a service
sudo systemctl enable --now nginx

# Disable and stop a service
sudo systemctl disable --now nginx

# Check whether a service is running
systemctl is-active nginx

# Check whether a service is enabled
systemctl is-enabled nginx

# Display the systemd unit configuration
systemctl cat nginx

# Reload systemd unit definitions after modifying unit files
sudo systemctl daemon-reload

##################################
# Test connectivity using ICMP
ping -c 4 172.16.30.240

# Display the network path to a destination
traceroute 172.16.30.240

# -w => timeout
# Test TCP connectivity to Elasticsearch
nc -vz -w 3 172.16.30.240 9200

# Test TCP connectivity to Kibana
nc -vz -w 3 172.16.30.241 5601

# Test TCP connectivity to Logstash
nc -vz -w 3 172.16.30.242 5044

# Test TCP connectivity to Fleet Server
nc -vz -w 3 172.16.30.241 8220

# Test TCP connectivity to Redis
nc -vz -w 3 172.16.30.79 6379


# Listen for incoming UDP messages on port 9000
nc -ul 9000

# Connect to the destination server using UDP
nc -u 172.16.30.242 9000


# Display all listening TCP and UDP sockets
sudo ss -lntup

# Display active TCP connections
ss -ntp

# Display established TCP connections
ss -nt state established

# Display configured DNS resolvers
cat /etc/resolv.conf

# Display static hostname mappings
cat /etc/hosts

# Resolve a domain name
nslookup example.com

# Query DNS records
dig example.com

# Display only the DNS answer
dig +short example.com

# Query a specific DNS server
dig @172.16.30.1 example.com

# Query an IPv4 address record
dig example.com A

# Query an IPv6 address record
dig example.com AAAA


# Display available packet capture interfaces
sudo tcpdump -D
 
# Capture ten packets from a specific interface
sudo tcpdump -i ens33 -nn -c 10

# Capture traffic on Elasticsearch port
sudo tcpdump -i any -nn port 9200

# Capture traffic on Fleet Server port
sudo tcpdump -i any -nn port 8220

# Capture traffic related to a specific host
sudo tcpdump -i any -nn host 10.254.254.12

# Capture DNS traffic
sudo tcpdump -i any -nn port 53

# Save captured packets to a PCAP file
sudo tcpdump -i any -w capture.pcap

# Read a PCAP file
sudo tcpdump -nn -r capture.pcap


# Capture UDP packets on port 9000
sudo tcpdump -i any -nn udp port 9000

# Capture NTP traffic
sudo tcpdump -i any -nn udp port 123

# Capture outgoing UDP traffic to a specific destination
sudo tcpdump -i any -nn udp and dst host 172.16.30.242

# Capture incoming UDP traffic from a specific source
sudo tcpdump -i any -nn udp and src host 172.16.30.243


# capture incoming UDP 
tcpdump -ni any host <dst-host> and udp port 514

tcpdump -ni any host <dst-host> and tcp port 514


# Simulate Syslog Traffic Using UDP
# Listen for incoming syslog messages on UDP port 514
sudo nc -ul 514


# Send a test syslog message using Netcat
echo "<14>INFO Application started" | nc -u -w 1 172.16.30.242 514

# Send an error message using Netcat
echo "<11>ERROR Database connection failed" | nc -u -w 1 172.16.30.242 514

# Send a syslog message using the logger utility
logger -n 172.16.30.242 -P 514 -d "Test syslog message"



```

## install docker
```sh
dnf install podman podman-compose




```


# uninstall elk
```sh

# on debain
systemctl stop elasticsearch

apt purge elasticsearch -y

rm -rf /etc/elasticsearch
rm -rf /var/lib/elasticsearch
rm -rf /var/log/elasticsearch
rm -rf /usr/share/elasticsearch
rm -rf /etc/default/elasticsearch


dpkg -i elasticsearch-9.5.5-amd64.deb


# on rhel
systemctl stop elasticsearch
rpm -e elasticsearch
rm -rf /var/lib/elasticsearch/
rm -rf /etc/elasticsearch/
rm -rf /usr/share/elasticsearch/
dnf autoremove -y
 

```


# ElasticSearch
```sh
# setup repository in rocky linux
# use below repository
---
https://repo.iut.ac.ir/
https://repo.iut.ac.ir/repo/repofiles/iutepel9.repo
https://repo.iut.ac.ir/repo/repofiles/iutrocky9.repo
---

# go to this website and download the elastic package
https://www.elastic.co/downloads/


dnf install lsof bash-completion vim nano tar zip unzip wget curl git net-tools traceroute htop tcpdump rsync jq tree tmux iperf3
 
# install and configure ntp server
dnf install chrony

vim /etc/chrony.conf
----
pool ntp.day.ir iburst

----
systemctl restart chronyd
timedatectl set-timezone Asia/Tehran



# you can use official repository 
vim /etc/yum.repos.d/elasticsearch.repo
----
[elasticsearch]
name=Elasticsearch repository for 9.x packages
baseurl=https://artifacts.elastic.co/packages/9.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=0
type=rpm-md

----

dnf repolist
dnf makecache
sudo dnf install --enablerepo=elasticsearch elasticsearch
sudo dnf install elasticsearch-<SPECIFIC.VERSION.NUMBER>


# or you can download the rpm or deb file directly
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.5.5-x86_64.rpm
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-9.5.5-x86_64.rpm.sha512
shasum -a 512 -c elasticsearch-9.5.5-x86_64.rpm.sha512
sudo rpm --install elasticsearch-9.5.5-x86_64.rpm
# output
--------------
warning: elasticsearch-9.5.5-x86_64.rpm: Header V4 RSA/SHA512 Signature, key ID d88e42b4: NOKEY
Creating elasticsearch group... OK
Creating elasticsearch user... OK
--------------------------- Security autoconfiguration information ------------------------------

Authentication and authorization are enabled.
TLS for the transport and HTTP layers is enabled and configured.

The generated password for the elastic built-in superuser is : EMurj3nG10PFwXOjDYD_

If this node should join an existing cluster, you can reconfigure this with
'/usr/share/elasticsearch/bin/elasticsearch-reconfigure-node --enrollment-token <token-here>'
after creating an enrollment token on your existing cluster.

You can complete the following actions at any time:

Reset the password of the elastic built-in superuser with
'/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic'.

Generate an enrollment token for Kibana instances with
 '/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana'.

Generate an enrollment token for Elasticsearch nodes with
'/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s node'.

# change password intractively
/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic -i



-------------------------------------------------------------------------------------------------
### NOT starting on installation, please execute the following statements to configure elasticsearch service to start automatically using systemd
 sudo systemctl daemon-reload
 sudo systemctl enable elasticsearch.service
### You can start elasticsearch service by executing
 sudo systemctl start elasticsearch.service

-----------------



# Configure Elasticsearch as a Single Node
vim /etc/elasticsearch/elasticsearch.yml
-----
node.name: el-node1-ir

#  Add the following configuration:
discovery.type: single-node
#  Comment the following setting if it exists:
# cluster.initial_master_nodes: ["localhost"]

network.host: 192.168.85.140
http.port: 9200
# Verify the data and log paths:
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch


-----
systemctl enable --now elasticsearch.service 
systemctl restart elasticsearch.service


# 
cd /usr/share/elasticsearch/bin/
ls
elasticsearch-reset-password -u elastic


# Check Elasticsearch cluster health
curl -k -u elastic https://localhost:9200/_cluster/health?pretty

curl -k -u elastic:EMurj3nG10PFwXOjDYD_ https://localhost:9200/_cluster/health?pretty

curl  --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic:EMurj3nG10PFwXOjDYD_ https://localhost:9200/_cluster/health?pretty



# ?v --> verbose
# List all nodes in the cluster
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ https://localhost:9200/_cat/nodes?v

# List all Elasticsearch indices
curl -k -u elastic https://localhost:9200/_cat/indices?v

# List all indices, including hidden and system indices
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ "https://localhost:9200/_cat/indices?v&expand_wildcards=all"



# work with index
# Create a new index named students
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X PUT "https://localhost:9200/students"





# Display the students index information
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ "https://localhost:9200/_cat/indices/students?v"



# Insert a student document with ID 1
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X PUT "https://localhost:9200/students/_doc/1" \
-H "Content-Type: application/json" \
-d '{
  "name": "Ali",
  "age": 25,
  "course": "Elasticsearch"
}'



# Retrieve the student document by ID
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ "https://localhost:9200/students/_doc/1?pretty"


# Count documents in the students index
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ "https://localhost:9200/students/_count?pretty"




# Create a new student document with ID 2
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X PUT "https://localhost:9200/students/_create/2" \
-H "Content-Type: application/json" \
-d '{
  "name": "Sara",
  "age": 23,
  "course": "Linux"
}'


curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X PUT "https://localhost:9200/students/_create/3" \
-H "Content-Type: application/json" \
-d '{
  "name": "ali",
  "age": 30,
  "course": "devops",
  "city": "shiraz"
}'

curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X PUT "https://localhost:9200/students/_create/11" \
-H "Content-Type: application/json" \
-d '{
  "name": "mohammad",
  "age": 18,
  "course": "ccna",
  "city": "darab"
}'


# Retrieve student document with ID 2
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ "https://localhost:9200/students/_doc/2?pretty"


# Update the age of student with ID 2
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X POST "https://localhost:9200/students/_update/2" \
-H "Content-Type: application/json" \
-d '{
  "doc": {
    "age": 24
  }
}'



# Delete student document with ID 2
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X DELETE "https://localhost:9200/students/_doc/2"


# Count all documents in the students index
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ "https://localhost:9200/students/_count?pretty"



# Retrieve all documents from the students index
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X GET "https://localhost:9200/students/_search?pretty" \
-H "Content-Type: application/json" \
-d '{
  "query": {
    "match_all": {}
  }
}'



# Search for students named Ali
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X GET "https://localhost:9200/students/_search?pretty" \
-H "Content-Type: application/json" \
-d '{
  "query": {
    "match": {
      "name": "Ali"
    }
  }
}'


# Find students between 20 and 30 years old
curl -k -u elastic:EMurj3nG10PFwXOjDYD_ -X GET "https://localhost:9200/students/_search?pretty" \
-H "Content-Type: application/json" \
-d '{
  "query": {
    "range": {
      "age": {
        "gte": 10,
        "lte": 20
      }
    }
  }
}'

```


# Setup kibana
```sh
rpm -i kibana-9.5.5-x86_64.rpm



# on elastic server create service token for kibana
curl -k -u elastic -X POST "https://172.16.30.240:9200/_security/service/elastic/kibana/credential/token/kibana-new"
# output is 
# {"created":true,"token":{"name":"kibana-new","value":"AAEAAWVsYXN0aWMva2liYW5hL2tpYmFuYS1uZXc6ZldZM3ExZnZSc09qUTBKbDVRT3dQUQ"}}[root@el-3


vim /etc/kibana/kibana.yml
----
server.port: 5601
server.host: "172.16.30.241"

# =================== System: Kibana Server (Optional) ===================
# Enables SSL and paths to the PEM-format SSL certificate and SSL key files, respectively.
# These settings enable SSL for outgoing requests from the Kibana server to the browser.
#server.ssl.enabled: false
#server.ssl.certificate: /path/to/your/server.crt
#server.ssl.key: /path/to/your/server.key

# =================== System: Elasticsearch ===================
# The URLs of the Elasticsearch instances to use for all your queries.
elasticsearch.hosts: ["https://172.16.30.240:9200"]
elasticsearch.serviceAccountToken: "AAEAAWVsYXN0aWMva2liYW5hL2tpYmFuYS1wcm9kOmktUkxSVkRCVFA2ZTdxcWJjeEhKbHc"
elasticsearch.ssl.verificationMode: none

# on elastic server copy ca certificate 
# ls -lah /etc/elasticsearch/certs/
# elasticsearch.ssl.certificateAuthorities: [ "/etc/kibana/certs/http_ca.crt" ]
# elasticsearch.ssl.verificationMode: full




map.includeElasticMapsService: false

map.tilemap.url: "https://tile.openstreetmap.org/{z}/{x}/{y}.png"

map.tilemap.options.attribution: "© OpenStreetMap contributors"
map.tilemap.options.maxZoom: 19

----

systemctl enable --now kibana.service
ss -nlpt



## setup with enrollment token
/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana

# verification code
/usr/share/kibana/bin/kibana-verification-code

# login with elastic user, 




# Dev-Tools
# now go tho kibana and search from dev tools
# create index with mapping
PUT /students_v2
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text"
      },
      "age": {
        "type": "integer"
      },
      "email": {
        "type": "keyword"
      },
      "created_at": {
        "type": "date"
      }
    }
  }
}



# create index
PUT /students_v4

# show created index
GET /_cat/indices/students_v4


# insert document
PUT /students_v4/_doc/1
{
  "name": "Ali",
  "age": 25,
  "course": "Elasticsearch"
}

# retrive document
GET students_v4/_doc/1

# go to discover and search
course : linux
course : el*


# Count documents in the students index
GEt /students_v4/_count

# Create a new student document with ID 2
PUT /students_v4/_create/2
{
  "name": "Sara",
  "age": 23,
  "course": "Linux"
}

# Create a new student document with ID 3
PUT /students_v4/_create/3
{
  "name": "mohsen",
  "age": 50,
  "course": "sysadmin"
}

# Create a new student document with ID 11
PUT /students_v4/_create/11
{
  "name": "mohsen",
  "age": 50,
  "course": "sysadmin",
  "city": "shiraz"
}


# retrive document with id 3
GET students_v4/_doc/3



# Update the age of student with ID 2
POST /students_v4/_update/11
{
  "doc": {
    "age": 43,
    "name": "iman"
  }
}

# retrive document with id 11
GET students_v4/_doc/11



# retrive document with id 2
GET students_v4/_doc/2

# Delete student document with ID 2
DELETE /students_v4/_doc/2


# retrive document with id 2
GET students_v4/_doc/2


# Count all documents in the students index
GET students_v4/_count


# Retrieve all documents from the students index
GET /students_v4/_search
{
  "query": {
    "match_all": {}
  }
}

# Search for students named Ali
GET /students_v4/_search
{
  "query": {
    "match": {
      "name": "Ali"
    }
  }
}


# Find students between 20 and 30 years old
GET /students_v4/_search
{
  "query": {
    "range": {
      "age": {
        "gte": 20,
        "lte": 30
      }
    }
  }
}




# setup ssl/tls for kibana web interface
mkdir -p /etc/kibana/cert
cd /etc/kibana/cert
dnf install openssl
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout kibana.key \
  -out kibana.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1,IP:192.168.132.2"

# openssl pkey -in kibana.key -pubout -out kibana.pub

chown -R  kibana: /etc/kibana/cert

vim /etc/kibana/kibana.yml
----
server.ssl.enabled: true
server.ssl.certificate: /etc/kibana/cert/kibana.crt
server.ssl.key: /etc/kibana/cert/kibana.key
----

systemctl restart  kibana.service


```

## example using python
```sh
# mapping
{
  "transaction_id": "TX-100012",
  "terminal_id": "98830456",
  "bank": "Tejarat",
  "city": "Tehran",
  "amount": 2500000,
  "status": "Failed",
  "response_code": "91",
  "response_time_ms": 2800,
  "@timestamp": "2026-11-21T10:30:00Z"
}



# Create a Python virtual environment
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate

# Install the HTTP client library
export PIP_INDEX_URL=https://package-mirror.liara.ir/repository/pypi/simple
pip install requests


# create index in elastic
PUT /pos-transactions
{
  "mappings": {
    "properties": {
      "transaction_id": { "type": "keyword" },
      "terminal_id": { "type": "keyword" },
      "bank": { "type": "keyword" },
      "city": { "type": "keyword" },
      "amount": { "type": "long" },
      "status": { "type": "keyword" },
      "response_code": { "type": "keyword" },
      "response_time_ms": { "type": "integer" },
      "@timestamp": { "type": "date" }
    }
  }
}


vim app.py
----------
import requests
import random
from datetime import datetime, timezone

# Elasticsearch server address
url = "https://192.168.132.2:9200/pos-transactions/_doc"

# Sample banks and cities
banks = ["Tejarat", "Mellat", "Melli"]
cities = ["Tehran", "Shiraz", "Mashhad"]

# Generate 100 transactions
for i in range(100):

    # Select random values
    bank = random.choice(banks)
    city = random.choice(cities)
    amount = random.randint(10000, 5000000)
    response_time = random.randint(100, 3000)

    # Generate transaction status
    status = random.choice(["Success", "Success", "Success", "Failed"])

    # Create transaction document
    transaction = {
        "transaction_id": "TX-" + str(i),
        "terminal_id": str(random.randint(10000000, 99999999)),
        "bank": bank,
        "city": city,
        "amount": amount,
        "status": status,
        "response_code": "00" if status == "Success" else "91",
        "response_time_ms": response_time,
        "@timestamp": datetime.now(timezone.utc).isoformat()
    }

    # Send transaction to Elasticsearch
    response = requests.post(
        url,
        json=transaction,
        auth=("elastic", "EMurj3nG10PFwXOjDYD_"),
        timeout=10,
        verify=False
)
    # Print result
    print(i, bank, city, status, response.status_code)

---------
python app.py




GET /pos-transactions/_count
GET /pos-transactions/_search
{
  "size": 10,
  "sort": [
    {
      "@timestamp": "desc"
    }
  ]
}

# failed transaction for tejarat bank
GET /pos-transactions/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "bank": "Tejarat" } },
        { "term": { "status": "Failed" } }
      ]
    }
  }
}


# find failed transaction in shiraz for tejarat bank
GET /pos-transactions/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "bank": "Tejarat" } },
        { "term": { "city": "Shiraz" } },
        { "term": { "status": "Failed" } }
      ]
    }
  }
}


curl -k -X GET "https://192.168.132.2:9200/pos-transactions/_search" \
  -u "elastic:elastic" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "bool": {
        "filter": [
          { "term": { "bank": "Tejarat" } },
          { "term": { "city": "Shiraz" } },
          { "term": { "status": "Failed" } }
        ]
      }
    }
  }'



# to see your data create dataview and create some dashboard
# create afew dashboard and some kql

# kql
city :"Tehran"  and status :"Failed"  
response_code :"91" 
response_time_ms > 2500 and status :"Failed" 

```


# Beats
## filebeats

[filebeat input types](https://www.elastic.co/docs/reference/beats/filebeat/configuration-filebeat-options)
```sh
rpm -i filebeat-9.5.5-x86_64.rpm

vim /etc/filebeat/filebeat.yml
----
output.elasticsearch:
  hosts: ["https://172.16.30.240:9200"]
  protocol: "https"

  username: "elastic"
  password: "YOUR_ELASTIC_PASSWORD"
  ssl.verification_mode: none

setup.kibana:
  host: "http://172.16.30.241:5601"
  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
----

# Validate Filebeat configuration
filebeat test config -e

# Test the connection to Elasticsearch
filebeat test output


# load dashboard
filebeat setup -e
systemctl enable filebeat.service --now

```

### read /var/log/app/app.log
```sh
mkdir -p /var/log/app

cat > /var/log/app/app.log <<'EOF'
2026-11-25 10:00:00 INFO Application started
2026-11-25 10:01:00 ERROR Database connection failed
2026-11-25 10:02:00 WARN High memory usage
EOF

vim /etc/filebeat/filebeat.yml
----
filebeat.inputs:
- type: filestream
  id: app-logs
  enabled: true
  paths:
    - /var/log/app/app.log

  fields:
    app_name: myapp
  fields_under_root: true

----
filebeat test config -c /etc/filebeat/filebeat.yml
filebeat test output -c /etc/filebeat/filebeat.yml

systemctl restart filebeat
journalctl -u filebeat -f

# list enable or disable modules
filebeat modules list


# query
app_name: myapp

echo "2027-11-25 10:00:00 INFO test1 " >> /var/log/app/app.log
echo "2027-11-25 10:00:00 INFO  test2" >> /var/log/app/app.log


# query
test*
error
high

```




### enable nginx module
```sh
filebeat modules list
filebeat modules enable nginx
filebeat modules disable nginx

vim /etc/filebeat/modules.d/nginx.yml
------
- module: nginx
  # Access logs
  access:
    enabled: true
# error logs
  error:
    enabled: true
-------
dnf install nginx
systemctl restart filebeat.service


```
http.response.status_code: 404
source.ip: 192.168.1.10

```sh

vim /etc/nginx/conf.d/app.conf
----
server {
    listen 8080;
    server_name web.test.local;

    location / {
        return 500;
    }
}
----

nginx -t
nginx -s reload
curl web.test.local:8080
wget web.test.local:8080
wget web.test.local:8080

```

### enable system module
```sh
filebeat modules enable system
vim /etc/filebeat/modules.d/system.yml
----
  # Syslog
  syslog:
    enabled: true

  # Authorization logs
  auth:
    enabled: true
----

filebeat test config -e


# Test the connection to Elasticsearch
filebeat test output

systemctl restart filebeat.service

```


### enable cisco module for reading syslog from cisco devices
```sh
filebeat modules enable cisco

vim /etc/filebeat/modules.d/cisco.yml
---------
- module: cisco
  ios:
    enabled: true
    var.syslog_host: 192.168.132.3
    var.syslog_port: 9002
--------

firewall-cmd --add-port=9002/udp --permanent
firewall-cmd --reload
firewall-cmd --list-all


systemctl restart filebeat.service

tcpdump -ni any -s0 -A 'udp port 9002'


# eve-ng
int eth 0/0
no sh
ip addr 192.168.135.10 255.255.255.0
exit
ip route 0.0.0.0 0.0.0.0 192.168.135.254
# test tcp connection check from cisco router
telnet 192.168.132.200 80

# test udp check from cisco router

# on the syslog server
nc -ul 514 # udp
nc -lv 514 # tcp


# Capture UDP Syslog packets
sudo tcpdump -ni any 'udp port 514'


logging host 192.168.132.2 transport udp port 9002




# config syslog cisco IOS/IOS-XE
conf t
service timestamps log datetime msec show-timezone
logging host 192.168.85.190 transport tcp port 9002
!logging host 192.168.132.3 transport tcp port 9002
logging trap informational  
logging origin-id hostname
exit

# create user and enable ssh
username iman privilege 15 secret iman
hostname router.iman.test
ip domain-name iman.local
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 2
transport input ssh
login local
do wr

# enable logging for authentication
conf t
login on-failure log
login on-success log
logging trap informational
logging buffered informational
end
write memory

# generate test log in cisco
send log 3 TEST_ERROR
send log 4 TEST_WARNING
send log 5 TEST_NOTICE
send log 6 TEST_INFORMATIONAL
send log 7 TEST_DEBUG

ssh \
  -o KexAlgorithms=+diffie-hellman-group14-sha1 \
  -o HostKeyAlgorithms=+ssh-rsa \
  -o PreferredAuthentications=password \
  -o PubkeyAuthentication=no \
  jack22@192.168.85.158



# filetr in kibana
event.module: "cisco" 
event.dataset: "cisco.ios" and event.severity: 4
event.dataset :"cisco.ios"  and event.code :"LOGIN_FAILED" 



# introduction to  ES|QL

FROM filebeat-*
| WHERE event.dataset == "cisco.ios"
| LIMIT 20

FROM filebeat-*
| WHERE event.severity == 4
| LIMIT 20



FROM filebeat-*
| WHERE event.dataset == "cisco.ios" and event.severity == 4
| LIMIT 20



FROM filebeat-*
| WHERE event.dataset == "cisco.ios"
  AND event.code == "LOGIN_FAILED"
| LIMIT 20


FROM filebeat-* | WHERE  event.code == "LOGIN_SUCCESS" | LIMIT 20

FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
  OR event.code == "LOGIN_SUCCESS"
| LIMIT 20

# KEEP
FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| KEEP @timestamp, event.code, message
| LIMIT 20


FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| KEEP @timestamp, event.code, message
| SORT @timestamp DESC
| LIMIT 10


FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| KEEP @timestamp, event.code, message
| SORT @timestamp ASC
| LIMIT 10


Login failed [user: iman] [Source: 10.212.134.11] [localport: 22] [Reason: Login Authentication Failed] at 04:55:24 UTC Wed Nov 25 2026

# The problem is that all the data is stored in the `Message` field. We want to extract the individual values into separate fields.



# simple example
ROW message = "user=iman ip=10.212.134.11"
| DISSECT message "user=%{username} ip=%{ip}"
| KEEP username, ip


# extrace from message when login failed
FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| DISSECT message "Login failed [user: %{username}] [Source: %{src_ip}] [localport: %{port}] [Reason: %{reason}] at %{log_time}"
| KEEP @timestamp, username, src_ip, port, reason
| LIMIT 20


ROW price = 50000, quantity = 3
| EVAL total = price * quantity
| KEEP price, quantity, total


# convert filed type using EVAL
FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| DISSECT message "Login failed [user: %{username}] [Source: %{src_ip}] [localport: %{port}] [Reason: %{reason}] at %{log_time}"
| EVAL source_ip = TO_IP(src_ip), local_port = TO_INTEGER(port)
| KEEP @timestamp, username, source_ip, local_port, reason
| LIMIT 100



# find most client ip with login failed
"Login failed [user: asdf] [Source: 10.212.134.11] [localport: 22] [Reason: Login Authentication Failed] at 05:06:06 UTC Wed Nov 25 2026"


# total failed login failed 
FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| STATS failed_count = COUNT(*)


# group by source ip 
FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| DISSECT message "Login failed [user: %{username}] [Source: %{src_ip}] [localport: %{port}] [Reason: %{reason}] at %{log_time}"
| EVAL source_ip = TO_IP(src_ip)
| STATS failed_count = COUNT(*) BY source_ip
| SORT failed_count DESC


# group by username
FROM filebeat-*
| WHERE event.code == "LOGIN_FAILED"
| DISSECT message "Login failed [user: %{username}] [Source: %{src_ip}] [localport: %{port}] [Reason: %{reason}] at %{log_time}"
| STATS failed_count = COUNT(*) BY username
| SORT failed_count DESC


FROM filebeat-*
| WHERE event.dataset == "cisco.ios" AND event.code == "LOGIN_FAILED"
| DISSECT message "Login failed [user: %{username}] [Source: %{src_ip}] [localport: %{port}] [Reason: %{reason}] at %{log_time}"
| EVAL source_ip = TO_IP(src_ip)
| STATS failed_count = COUNT(*) BY username
| WHERE failed_count >= 3
| SORT failed_count DESC
| LIMIT 10


# using grok
User iman connected from 10.212.134.11 port 22

ROW message = "User iman connected from 10.212.134.11 port 22"
| GROK message "User %{WORD:username} connected from %{IP:source_ip} port %{INT:port}"
| KEEP username, source_ip, port

# create some dashboard
## Failed Login Attempts by Source IP
FROM filebeat-*
| WHERE event.dataset == "cisco.ios" AND event.code == "LOGIN_FAILED"
| DISSECT message "Login failed [user: %{username}] [Source: %{src_ip}] [localport: %{port}] [Reason: %{reason}] at %{log_time}"
| STATS failed_count = COUNT(*) BY src_ip
| SORT failed_count DESC
| LIMIT 10

```
![dash1](image.png)





```sh
# Failed Login Attempts by Username
FROM filebeat-*
| WHERE event.dataset == "cisco.ios" AND event.code == "LOGIN_FAILED"
| DISSECT message "Login failed [user: %{username}] [Source: %{src_ip}] [localport: %{port}] [Reason: %{reason}] at %{log_time}"
| STATS failed_count = COUNT(*) BY username
| SORT failed_count DESC
| LIMIT 10

```


### syslog input
```sh
vim /etc/filebeat/filebeat.yml
------
- type: syslog
  enabled: true
  format: auto

  protocol.udp:
    host: "0.0.0.0:5514"

  tags: ["syslog", "lab"]

  fields:
    app_name: custom-syslog
  fields_under_root: true

------
systemctl restart filebeat.service


# -d : udp
# -T : tcp
logger -n 192.168.85.190 -P 5514 -d "This is a test syslog message"

# set ip address in fortigate
-------------------
config system interface
    edit "wan2"
        set mode static
        set ip 192.168.10.2 255.255.255.0
        set allowaccess ping https ssh
    next
end


# add default gateway
config router static
    edit 0
        set dst 0.0.0.0 0.0.0.0
        set gateway 192.168.10.1
        set device "wan2"
    next
end


show system interface wan2

get router info routing-table all


execute ping 192.168.10.1


# set syslog in fortigate
config log syslogd setting
    set status enable
    set server "192.168.132.3"
    set mode udp
    set port 5514
    set format default
    set facility local7
end

-------------------

# config syslog cisco
------------
conf t
service timestamps log datetime msec show-timezone
logging host 192.168.85.190 transport udp port 5514
logging trap informational  
logging origin-id hostname
exit
------------


# Capture FortiGate Syslog packets
sudo tcpdump -ni any udp port 5514 -A

# now login or logout on fortigate
```



### enable netflow module
```sh
filebeat modules enable netflow

vim /etc/filebeat/modules.d/netflow.yml
----
- module: netflow
  log:
    enabled: true
    var:
      netflow_host: 0.0.0.0
      netflow_port: 2055
      # internal_networks specifies which networks are considered internal or private
      # you can specify either a CIDR block or any of the special named ranges listed
      # at: https://www.elastic.co/guide/en/beats/filebeat/current/defining-processors.html#condition-network
      internal_networks:
        - private
----

firewall-cmd --add-port=2055/udp --permanent
firewall-cmd --reload

systemctl restart filebeat.service

ss -lunp | grep 2055


# config netflow in cisco ios
-----------
conf t

flow record NETFLOW-RECORD
 match ipv4 source address
 match ipv4 destination address
 match ipv4 protocol
 match transport source-port
 match transport destination-port
 match interface input
 collect counter bytes long
 collect counter packets long
 collect timestamp sys-uptime first
 collect timestamp sys-uptime last
 exit

flow exporter NETFLOW-EXPORTER
 destination 192.168.132.3
 source ethernet 0/0
 transport udp 2055
 export-protocol netflow-v9
 exit

flow monitor NETFLOW-MONITOR
 record NETFLOW-RECORD
 exporter NETFLOW-EXPORTER
 cache timeout active 60
 cache timeout inactive 15
 exit

interface ethernet 0/0
 ip flow monitor NETFLOW-MONITOR input
 exit

end



configure terminal

interface eth 0/0
 description WAN-Interface
 ip nat outside


interface eth 0/1
 description LAN-Interface
 ip nat inside


access-list 10 permit 10.10.10. 0.0.0.255
ip nat inside source list 10 interface ethernet0/0 overload


-----------------------


sudo tcpdump -i any -nn port 2055

```



[filebeat input type](https://www.elastic.co/docs/reference/beats/filebeat/configuration-filebeat-options)

### read custom log and add property
#### example 1 - send custom data
```sh
sudo mkdir -p /var/log/myapp

echo "User logged in successfully" | sudo tee /var/log/myapp/app.log
echo "Database connection failed" | sudo tee -a /var/log/myapp/app.log

vim /etc/filebeat/filebeat.yml
------
filebeat.inputs:
- type: filestream
  id: myapp-logs
  enabled: true
  paths:
    - /var/log/myapp/app.log
  fields:
    name: lab-log
  fields_under_root: true

# or you can use this pattern
filebeat.inputs:
- type: filestream
  id: myapp-logs
  enabled: true
  paths:
    - /var/log/myapp/app.log

  processors:
  - add_fields:
      target: custom
      fields:
        environment: "lab"
        application: "myapp"
        department: "IT"
        server_role: "application"

------

# kql: custom.department :"IT" 

```


#### example 2 - send custom data(timezone--> Asia/tehran)
```sh
# log type
# 2026-11-04 10:30:00 | ERROR | payment-service | Payment failed

PUT _ingest/pipeline/myapp-pipeline
{
  "description": "My first ingest pipeline",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{TIMESTAMP_ISO8601:custom.log_time} \\| %{LOGLEVEL:log.level} \\| %{DATA:service.name} \\| %{GREEDYDATA:custom.description}"
        ]
      }
    },
    {
      "date": {
        "field": "custom.log_time",
        "formats": ["yyyy-MM-dd HH:mm:ss"],
        "target_field": "@timestamp",
        "timezone": "Asia/Tehran"
      }
    },
    {
      "set": {
        "field": "custom.environment",
        "value": "lab"
      }
    }
  ]
}


# test pipeline
POST _ingest/pipeline/myapp-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "2026-11-04 10:30:00 | ERROR | payment-service | Payment failed"
      }
    }
  ]
}



vim /etc/filebeat/filebeat.yml
------
filebeat.inputs:
- type: filestream
  id: myapp-logs
  enabled: true
  paths:
    - /var/log/myapp/app.log
  pipeline: "myapp-pipeline"
------

echo "2026-11-04 12:40:00 | INFO | auth-service | User logged in" | sudo tee -a /var/log/myapp/app.log
echo "2026-11-04 09:41:00 | ERROR | payment-service | Payment failed" | sudo tee -a /var/log/myapp/app.log
echo "2026-11-04 11:42:00 | WARN | database-service | Connection timeout" | sudo tee -a /var/log/myapp/app.log
echo "2026-11-04 18:43:00 | DEBUG | api-service | Request received" | sudo tee -a /var/log/myapp/app.log
echo "2026-11-04 20:44:00 | INFO | order-service | Order created successfully" | sudo tee -a /var/log/myapp/app.log

vim app.sh
------
#!/bin/bash

LOG_FILE="/var/log/myapp/app.log"

mkdir -p "$(dirname "$LOG_FILE")"

while true; do
    TIMESTAMP=$(TZ=Asia/Tehran date '+%Y-%m-%d %H:%M:%S')

    case $((RANDOM % 4)) in
        0)
            LEVEL="INFO"
            SERVICE="order-service"
            MESSAGE="Order created successfully"
            ;;
        1)
            LEVEL="ERROR"
            SERVICE="payment-service"
            MESSAGE="Payment failed"
            ;;
        2)
            LEVEL="WARN"
            SERVICE="database-service"
            MESSAGE="Connection timeout"
            ;;
        3)
            LEVEL="DEBUG"
            SERVICE="api-service"
            MESSAGE="Request received"
            ;;
    esac

    echo "$TIMESTAMP | $LEVEL | $SERVICE | $MESSAGE" >> "$LOG_FILE"

    sleep $((RANDOM % 4))
done
------

```

![test](img/12.png)




#### example 3 - send custom data(timezone --> UTC)
```sh

# /var/log/shop-api/access.log
vim app.py
------
import argparse
import random
import time
from datetime import datetime, timezone
from pathlib import Path

# Endpoint-specific response time settings
ENDPOINTS = [
    {"method": "GET", "path": "/api/products", "min_ms": 20, "max_ms": 100, "slow_chance": 0.05},
    {"method": "GET", "path": "/api/orders", "min_ms": 200, "max_ms": 700, "slow_chance": 0.30},
    {"method": "POST", "path": "/api/login", "min_ms": 100, "max_ms": 400, "slow_chance": 0.20},
    {"method": "POST", "path": "/api/orders", "min_ms": 800, "max_ms": 1800, "slow_chance": 0.50},
    {"method": "GET", "path": "/api/users", "min_ms": 30, "max_ms": 150, "slow_chance": 0.05},
    {"method": "DELETE", "path": "/api/cart", "min_ms": 100, "max_ms": 350, "slow_chance": 0.10},
    {"method": "PUT", "path": "/api/profile", "min_ms": 400, "max_ms": 900, "slow_chance": 0.25},
    {"method": "GET", "path": "/api/health", "min_ms": 5, "max_ms": 30, "slow_chance": 0.00},
]

# Fixed client IP addresses
CLIENT_IPS = [
    "10.20.30.10",
    "10.20.30.20",
    "10.20.30.30",
    "10.20.30.40",
    "10.20.30.50",
    "192.168.10.10",
    "192.168.10.20",
    "192.168.10.30",
    "172.16.30.10",
    "172.16.30.20",
]

# Relative traffic share for each IP
IP_WEIGHTS = [25, 20, 15, 12, 10, 7, 5, 3, 2, 1]

SLOW_EXTRA_MIN_MS = 500
SLOW_EXTRA_MAX_MS = 1800


def log_line(rng):
    endpoint = rng.choice(ENDPOINTS)

    method = endpoint["method"]
    path = endpoint["path"]

    roll = rng.random()
    status = (
        200 if roll < 0.61 else
        201 if roll < 0.69 else
        400 if roll < 0.77 else
        401 if roll < 0.84 else
        404 if roll < 0.91 else
        500 if roll < 0.97 else
        503
    )

    # Response time based on endpoint configuration
    duration = rng.randint(
        endpoint["min_ms"],
        endpoint["max_ms"]
    )

    # Add occasional latency spikes
    if rng.random() < endpoint["slow_chance"]:
        duration += rng.randint(
            SLOW_EXTRA_MIN_MS,
            SLOW_EXTRA_MAX_MS
        )

    level = (
        "ERROR" if status >= 500 else
        "WARN" if status >= 400 else
        "INFO"
    )

    # Choose from only 10 fixed client IPs
    client_ip = rng.choices(
        CLIENT_IPS,
        weights=IP_WEIGHTS,
        k=1
    )[0]

    timestamp = (
        datetime.now(timezone.utc)
        .isoformat(timespec="milliseconds")
        .replace("+00:00", "Z")
    )

    return (
        f"{timestamp} {level} "
        f"service=shop-api "
        f"client={client_ip} "
        f"method={method} "
        f"path={path} "
        f"status={status} "
        f"duration_ms={duration}\n"
    )


def main():
    parser = argparse.ArgumentParser(
        description="Generate synthetic shop-api logs"
    )

    parser.add_argument(
        "--file",
        default="/var/log/shop-api/access.log",
        help="Output log file"
    )
    parser.add_argument(
        "--interval",
        type=float,
        default=1.0,
        help="Seconds between events"
    )
    parser.add_argument(
        "--count",
        type=int,
        default=0,
        help="Number of events; 0 means continuous"
    )
    parser.add_argument(
        "--seed",
        type=int,
        default=None,
        help="Random seed"
    )

    args = parser.parse_args()

    if args.interval < 0 or args.count < 0:
        parser.error(
            "--interval and --count must be non-negative"
        )

    rng = random.Random(args.seed)

    path = Path(args.file)
    path.parent.mkdir(parents=True, exist_ok=True)

    n = 0

    try:
        with path.open(
            "a",
            encoding="utf-8",
            buffering=1
        ) as logfile:
            while not args.count or n < args.count:
                logfile.write(log_line(rng))
                n += 1

                if args.interval:
                    time.sleep(args.interval)

    except KeyboardInterrupt:
        pass

    print(f"Wrote {n} events to {path}")


if __name__ == "__main__":
    main()

------

# create ingest pipline
PUT _ingest/pipeline/shop-api-parser
{
  "description": "Parse Shop API logs",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{TIMESTAMP_ISO8601:temp_timestamp} %{LOGLEVEL:log.level} service=%{NOTSPACE:service.name} client=%{IP:client.ip} method=%{WORD:http.request.method} path=%{NOTSPACE:url.path} status=%{INT:http.response.status_code:int} duration_ms=%{INT:duration_ms:int}"
        ]
      }
    },
    {
      "date": {
        "field": "temp_timestamp",
        "formats": ["ISO8601"],
        "target_field": "@timestamp",
        "timezone": "UTC"
      }
    },
    {
      "remove": {
        "field": "temp_timestamp"
      }
    }
  ]
}


# test the parser
POST _ingest/pipeline/shop-api-parser/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "2026-11-02T10:52:59.763Z ERROR service=shop-api client=10.20.30.84 method=PUT path=/api/profile status=500 duration_ms=520"
      }
    }
  ]
}

sudo vim /etc/filebeat/filebeat.yml
-----------
- type: filestream
  id: shop-api-lab
  enabled: true
  paths:
    - /var/log/shop-api/access.log
  pipeline: shop-api-parser
  fields:
    application: shop-api
    team: devops
    project: grok-training
  fields_under_root: true
-----------



sudo python3 app3.py   --file /var/log/shop-api/access.log   --interval 0.1   --count 10000

systemctl restart filebeat.service


TZ=Asia/Tehran date -d '2026-11-05T07:34:00.663Z' '+%Y-%m-%d %H:%M:%S.%3N %Z'

```

![alt text](img/13.png)
![alt text](img/14.png)

count(kql='http.response.status_code >= 500') / count()
![alt text](img/15.png)


![alt text](img/16.png)

![alt text](img/17.png)



#### example 4 - mqtt(Message Queuing Telemetry Transport)

```sh
mkdir mqtt
cd mqtt
# sudo dnf install -y mosquitto

mkdir config data log
vim config/mosquitto.conf
-----
listener 1883
allow_anonymous true

# Persistence Configuration
persistence true
persistence_location /mosquitto/data/
persistence_file mosquitto.db
autosave_interval 60
autosave_on_changes false

# Logging Configuration
log_dest file /mosquitto/log/mosquitto.log
log_type all
connection_messages true
log_timestamp true
-----

vim docker-compose.yml
-----
version: "3"
services:
  mosquitto:
    image: hub.hamdocker.ir/eclipse-mosquitto
    container_name: mosquitto
    restart: always
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./config:/mosquitto/config
      - ./data:/mosquitto/data
      - ./log:/mosquitto/log
-----

docker compose up -d


mosquitto_sub -h localhost -t 'datacenter/#' -v


mosquitto_pub -h localhost \
  -t 'datacenter/room-a/sensor-01' \
  -m '{"temperature":28.5,"humidity":45}'



python3 -m venv venv
source venv/bin/activate

export PIP_INDEX_URL=https://package-mirror.liara.ir/repository/pypi/simple
pip install paho-mqtt


vim mqtt_sensors.py
-----
import json
import random
import time
import argparse
from datetime import datetime, timezone

import paho.mqtt.client as mqtt

SENSORS = [
    {"id": "sensor-01", "location": "room-a", "temp": 23, "humidity": 42, "power": 2100},
    {"id": "sensor-02", "location": "room-a", "temp": 29, "humidity": 46, "power": 2900},
    {"id": "sensor-03", "location": "room-b", "temp": 24, "humidity": 62, "power": 2400},
    {"id": "sensor-04", "location": "room-b", "temp": 27, "humidity": 45, "power": 4200},
    {"id": "sensor-05", "location": "room-c", "temp": 22, "humidity": 40, "power": 1800},
]


def generate_event(sensor):
    temperature = sensor["temp"] + random.uniform(-2, 2)
    humidity = sensor["humidity"] + random.uniform(-6, 6)
    power = sensor["power"] + random.uniform(-250, 250)

    # Simulate temperature spikes on sensor-02
    if sensor["id"] == "sensor-02" and random.random() < 0.30:
        temperature += random.uniform(5, 120)

    # Simulate humidity spikes on sensor-03
    if sensor["id"] == "sensor-03" and random.random() < 0.20:
        humidity += random.uniform(8, 180)

    temperature = round(temperature, 2)
    humidity = round(max(0, min(100, humidity)), 2)
    power = round(max(0, power), 2)

    if temperature >= 35 or humidity >= 75:
        status = "critical"
    elif temperature >= 30 or humidity >= 65:
        status = "warning"
    else:
        status = "normal"

    return {
        "timestamp": datetime.now(timezone.utc)
        .isoformat(timespec="milliseconds")
        .replace("+00:00", "Z"),
        "device_id": sensor["id"],
        "location": sensor["location"],
        "temperature": temperature,
        "humidity": humidity,
        "power_watt": power,
        "status": status,
    }


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--host", default="localhost")
    parser.add_argument("--port", type=int, default=1883)
    parser.add_argument("--interval", type=float, default=2.0)
    parser.add_argument("--count", type=int, default=0)
    args = parser.parse_args()

    if args.interval < 0 or args.count < 0:
        parser.error("--interval and --count must be non-negative")

    client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
    client.connect(args.host, args.port, keepalive=60)
    client.loop_start()

    sent = 0

    try:
        while args.count == 0 or sent < args.count:
            for sensor in SENSORS:
                if args.count and sent >= args.count:
                    break

                event = generate_event(sensor)
                topic = f"datacenter/{sensor['location']}/{sensor['id']}"
                payload = json.dumps(event)

                result = client.publish(topic, payload, qos=1)
                result.wait_for_publish()

                if result.rc != mqtt.MQTT_ERR_SUCCESS:
                    raise RuntimeError(
                        f"MQTT publish failed: {result.rc}"
                    )

                print(f"{topic} -> {payload}")
                sent += 1

            if args.count == 0 or sent < args.count:
                time.sleep(args.interval)

    except KeyboardInterrupt:
        print("\nStopped by user")

    finally:
        client.disconnect()
        client.loop_stop()

    print(f"Published {sent} MQTT messages")


if __name__ == "__main__":
    main()


-----

python3 mqtt_sensors.py --interval 0.5 --count 1000 --host 192.168.132.200 --port 1883

PUT _ingest/pipeline/mqtt-iot-pipeline
{
  "description": "Parse MQTT IoT sensor events",
  "processors": [
    {
      "json": {
        "field": "message",
        "target_field": "iot"
      }
    },
    {
      "date": {
        "field": "iot.timestamp",
        "formats": ["ISO8601"],
        "target_field": "@timestamp",
        "timezone": "UTC"
      }
    },
    {
      "set": {
        "field": "event.dataset",
        "value": "mqtt.sensors"
      }
    }
  ]
}

POST _ingest/pipeline/mqtt-iot-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "{\"timestamp\":\"2026-11-05T11:30:00.123Z\",\"device_id\":\"sensor-02\",\"location\":\"room-a\",\"temperature\":36.8,\"humidity\":44.5,\"power_watt\":3150,\"status\":\"critical\"}"
      }
    }
  ]
}




vim /etc/filebeat/filebeat.yml
-----
- type: mqtt
  enabled: true
  hosts:
    - tcp://192.168.85.190:1883
  topics:
    - datacenter/#
  qos: 1
  client_id: filebeat-iot-lab
  pipeline: mqtt-iot-pipeline
  clean_session: false

-----

sudo filebeat test config
sudo filebeat test output

sudo systemctl restart filebeat


GET filebeat-*/_search
{
  "size": 5,
  "query": {
    "term": {
      "event.dataset": "mqtt.sensors"
    }
  },
  "sort": [
    {
      "@timestamp": {
        "order": "desc"
      }
    }
  ]
}


event.dataset:"mqtt.sensors" 

```
![img](img/45.png)


## metricbeat
```sh
rpm -i metricbeat-9.5.5-x86_64.rpm


vim /etc/metricbeat/metricbeat.yml
----

output.elasticsearch:
  hosts: ["https://172.16.30.240:9200"]
  protocol: "https"

  username: "elastic"
  password: "YOUR_ELASTIC_PASSWORD"
  ssl.verification_mode: none

setup.kibana:
  host: "http://172.16.30.241:5601"
  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
  ssl.verification_mode: none

----

metricbeat modules list
metricbeat modules enable system
vim /etc/metricbeat/modules.d/system.yml
------

-------

# Validate Filebeat configuration
metricbeat test config -e

# Test the connection to Elasticsearch
metricbeat test output

metricbeat setup -e

systemctl enable --now  metricbeat.service
```

### system modules and go to stack monitoring
```sh
# if you want to monitor your cluster you  have to enable elasticsearch-xpack module in metricbeat

metricbeat modules enable elasticsearch-xpack
vim /etc/metricbeat/modules.d/elasticsearch-xpack.yml
-------
- module: elasticsearch
  metricsets:
    - ccr
    - cluster_stats
    - enrich
    - index
    - index_recovery
    - index_summary
    - ingest_pipeline
    - ml_job
    - node
    - node_stats
    - pending_tasks
    - security_stats
    - shard
  xpack.enabled: true
  period: 10s
  hosts: ["https://localhost:9200"]
  username: "elastic"
  password: "elastic"
  #api_key: "foo:bar"
  #scope: node
  ssl.certificate_authorities: ["/etc/elasticsearch/certs/http_ca.crt"]
-------


systemctl restart metricbeat.service


# create encryption key for kibana for encript rule and object
openssl rand -hex 32

vim /etc/kibana/kibana.yml
----
xpack.encryptedSavedObjects.encryptionKey: "540e72c4306ac213313e43bad53dd7414fbef2a98f9ee2cb62cae876bd0e7b04"
----
systemctl restart kibana


# now go to stack monitoring
```




### enable nginx module
```sh
metricbeat modules list | grep nginx

metricbeat modules enable nginx


vim /etc/nginx/nginx.conf
---
    server {
        listen       80;
        listen       [::]:80;
        server_name  _;
        root         /usr/share/nginx/html;

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;

        location /nginx_status {
                stub_status;
                allow 127.0.0.1;
                deny all;
        }
    }

---
nginx -t
nginx -s reload

curl http://127.0.0.1/nginx_status

vim /etc/metricbeat/modules.d/nginx.yml
---
- module: nginx
  metricsets:
    - stubstatus
  period: 10s

  # Nginx hosts
  hosts: ["http://127.0.0.1"]

  # Path to server status. Default nginx_status
  server_status_path: "nginx_status"

  #username: "user"
  #password: "secret"
---

metricbeat test modules nginx
systemctl restart metricbeat

# test 
vim app.sh
-----

#!/bin/bash

while true
do
    curl -s -o /dev/null http://127.0.0.1/
    sleep 0.01
done
----

bash app.sh

```

### enable postgresql module
[install postgresql](https://www.postgresql.org/download/linux/redhat/)
```sh
# Install the repository RPM:
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-10-x86_64/pgdg-redhat-repo-latest.noarch.rpm

dnf makecache -y
# Install PostgreSQL:
sudo dnf install -y postgresql18-server

# Optionally initialize the database and enable automatic start:
sudo /usr/pgsql-18/bin/postgresql-18-setup initdb
sudo systemctl enable postgresql-18
sudo systemctl start postgresql-18

su - postgres
psql
CREATE USER metricbeat WITH PASSWORD 'YOUR_PASSWORD';
GRANT pg_monitor TO metricbeat;

create database zbx;
\l
exit
exit


metricbeat modules enable postgresql

vim /etc/metricbeat/modules.d/postgresql.yml
-----
- module: postgresql
  metricsets:
    - database
    - bgwriter
    - activity
  period: 10s
  hosts: ["postgres://127.0.0.1:5432/postgres?sslmode=disable"]
  username: metricbeat
  password: YOUR_PASSWORD
----

metricbeat test modules postgresql
systemctl restart metricbeat

# go to dashboard and see the postgresql dashboard

# create test db
sudo -u postgres createdb shopdb
sudo -u postgres psql -d shopdb

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INT,
    amount NUMERIC(10,2),
    status VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW()
);


INSERT INTO orders (customer_id, amount, status)
SELECT
    (random() * 10000)::INT,
    (random() * 1000)::NUMERIC(10,2),
    CASE WHEN random() > 0.5 THEN 'paid' ELSE 'pending' END
FROM generate_series(1, 100000);

\dt

select * from orders limit 10;
exit


vim query.sh
----
#!/bin/bash

while true
do
    sudo -u postgres psql -d shopdb -c \
    "SELECT COUNT(*), AVG(amount) FROM orders;" > /dev/null

    sudo -u postgres psql -d shopdb -c \
    "UPDATE orders SET amount = amount + 1 WHERE id = (random() * 100000)::INT;" > /dev/null

    sudo -u postgres psql -d shopdb -c \
    "INSERT INTO orders (customer_id, amount, status)
     VALUES (100, random()*1000, 'paid');" > /dev/null

    sleep 0.2
done
----


sudo dnf install postgresql18-contrib
vim /var/lib/pgsql/18/data/postgresql.conf
-----
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = all
----

sudo systemctl restart postgresql-18.service
sudo -u postgres psql -d postgres -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;"

# enable statement in metricbeat
vim /etc/metricbeat/modules.d/postgresql.yml
-----
- module: postgresql
  metricsets:
    - database
    - bgwriter
    - activity
    - statement
  period: 10s
  hosts: ["postgres://127.0.0.1:5432/postgres?sslmode=disable"]
  username: metricbeat
  password: YOUR_PASSWORD
----

systemctl restart metricbeat

```
### enable docker module
```sh
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo

sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker

# when you use podman
sudo systemctl enable --now podman.socket
sudo ls -l /run/podman/podman.sock


metricbeat modules enable docker
vim /etc/metricbeat/modules.d/docker.yml
---
- module: docker
  enabled: true
  metricsets:
    - container
    - cpu
    - memory
    - network
    - diskio
    - info
    - healthcheck
  hosts: ["unix:///var/run/docker.sock"]
  period: 10s
---
docker run -d \
  --name nginx-test \
  -p 8080:80 \
  --restart no \
  nginx:alpine

metricbeat test modules docker
systemctl restart metricbeat

```






## packetbeat

```sh
rpm -i packetbeat-9.5.5-x86_64.rpm

vim /etc/packetbeat/packetbeat.yml
---
packetbeat.interfaces.device: any

output.elasticsearch:
  hosts: ["https://172.16.30.240:9200"]
  protocol: "https"

  username: "elastic"
  password: "YOUR_ELASTIC_PASSWORD"
  ssl.verification_mode: none

setup.kibana:
  host: "http://172.16.30.241:5601"
  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
  ssl.verification_mode: none

---
packetbeat test config
packetbeat test output
packetbeat setup -e

systemctl enable --now packetbeat

# see the dns dashboard
ping google.com
ping yahoo.com
ping faradars.org

```





## Heartbeat
```sh
rpm -i heartbeat-9.5.5-x86_64.rpm

vim /etc/heartbeat/heartbeat.yml
-----

output.elasticsearch:
  hosts: ["https://172.16.30.240:9200"]
  protocol: "https"

  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
  ssl.verification_mode: none

setup.kibana:
  host: "http://172.16.30.241:5601"
  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
  ssl.verification_mode: none


heartbeat.monitors:
- type: icmp
  id: router
  name: "router"
  hosts: ["172.16.30.1"]
  schedule: '@every 5s'

- type: icmp
  id: elastic
  name: "elastic"
  hosts: ["172.16.30.240"]
  schedule: '@every 5s'

# SSH TCP Port
- type: tcp
  id: ssh-check
  name: SSH Port 22
  hosts: ["192.168.1.10:22"]
  schedule: '@every 10s'

# PostgreSQL TCP
- type: tcp
  id: postgres-check
  name: PostgreSQL 5432
  hosts: ["192.168.1.20:5432"]
  schedule: '@every 10s'

# HTTP
- type: http
  id: nginx-http
  name: Nginx HTTP
  hosts: ["http://192.168.1.10:80"]
  check.response.status: [200]
  schedule: '@every 10s'

-----

heartbeat test config
heartbeat test output
heartbeat setup -e

systemctl enable --now heartbeat-elastic.service

# there is no dashboard for heartbeat
# you can create dashboard
# use this filter
monitor.id :"nginx-http" 
monitor.id :"postgres-check"  
monitor.type: *

----
monitor.type :"http" 
monitor.type :"icmp" 
monitor.type :"udp" 





```


## AuditBeat
```sh
rpm -i auditbeat-9.5.5-x86_64.rpm

vim /etc/auditbeat/auditbeat.yml
--------

output.elasticsearch:
  hosts: ["https://172.16.30.240:9200"]
  protocol: "https"

  username: "elastic"
  password: "YOUR_ELASTIC_PASSWORD"
  ssl.verification_mode: none

setup.kibana:
  host: "https://172.16.30.241:5601"
  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
  ssl.verification_mode: none
--------

auditbeat test config
auditbeat test output
auditbeat setup -e

systemctl enable --now auditbeat
systemctl restart auditbeat


systemctl enable --now auditbeat
systemctl restart auditbeat


```







# keystore
```sh

# logstash
# Create the Logstash keystore
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash create  # create file in /etc/logstash/logstash.keystore


# Add Elasticsearch password to the keystore
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash add ES_PWD

# update Elasticsearch password to the keystore
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash add ES_PWD


# List the stored secret names
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash list

# Remove the Elasticsearch password from the keystore
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash remove ES_PWD


# Set the keystore owner and permissions
sudo chown logstash:root /etc/logstash/logstash.keystore
sudo chmod 600 /etc/logstash/logstash.keystore


# example output
output {
  elasticsearch {
    hosts => ["https://172.16.30.240:9200"]

    user => "elastic"
    password => "${ES_PWD}"

    ssl_certificate_authorities => [
      "/etc/logstash/certs/http_ca.crt"
    ]



# filebeat
# Create the Filebeat keystore
filebeat keystore create

ls -lah /var/lib/filebeat/filebeat.keystore

# Add Elasticsearch password
filebeat keystore add ES_PWD

# List stored key names
filebeat keystore list


# example output
output.elasticsearch:
  hosts: ["https://172.16.30.240:9200"]
  username: "elastic"
  password: "${ES_PWD}"


# Remove a key from Filebeat keystore
filebeat keystore remove ES_PWD





# Elasticsearch keystore
# example used for connecting to s3 object storage
/usr/share/elasticsearch/bin/elasticsearch-keystore

ls /etc/elasticsearch/elasticsearch.keystore

# List Elasticsearch secure settings
sudo /usr/share/elasticsearch/bin/elasticsearch-keystore list

# Store the S3 access key
sudo /usr/share/elasticsearch/bin/elasticsearch-keystore add s3.client.default.access_key
# Store the S3 secret key
sudo /usr/share/elasticsearch/bin/elasticsearch-keystore add s3.client.default.secret_key



# kibana keystore
# Create the Kibana keystore

# Create the Kibana keystore
sudo -u kibana /usr/share/kibana/bin/kibana-keystore create

# Store the Elasticsearch service account token
sudo -u kibana /usr/share/kibana/bin/kibana-keystore add elasticsearch.serviceAccountToken

# List stored setting names
sudo -u kibana /usr/share/kibana/bin/kibana-keystore list

```




# logstash
![alt text](img/11.png)
```sh
rpm -i logstash-9.5.5-x86_64.rpm
```

## example - 1
```sh

# Create the application log directory
sudo mkdir -p /var/log/myapp

# Create the application log file
sudo vim /var/log/myapp/app.log
-------
2026-11-29T09:00:00Z INFO payment 200 150 Request completed successfully
2026-11-29T09:00:05Z ERROR payment 500 2500 Database connection failed
2026-11-29T09:00:10Z WARN auth 401 350 Invalid user credentials
2026-11-29T09:00:15Z INFO order 201 200 Order created successfully
2026-11-29T09:00:20Z ERROR order 503 4100 Service temporarily unavailable
-------

# TIMESTAMP LEVEL SERVICE STATUS DURATION MESSAGE

# Create the first Logstash configuration
sudo vim /etc/logstash/conf.d/myapp.conf
-------
input {
  file {
    path => "/var/log/myapp/app.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/myapp.sincedb"
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
-------

# Allow the Logstash service user to read the log file
sudo chmod 755 /var/log/myapp
sudo chmod 644 /var/log/myapp/app.log


systemctl restart logstash
journalctl -u logstatsh -f

# now open another session and run below 
echo "2026-11-29T09:00:20Z ERROR order 503 4100 Service temporarily unavailable" >> /var/log/myapp/app.log

```
## example - 2 
```sh

sudo vim /etc/logstash/conf.d/myapp.conf
----------
input {
  file {
    path => "/var/log/myapp/app.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/myapp.sincedb"
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:log_time} %{LOGLEVEL:[log][level]} %{WORD:[service][name]} %{INT:[http][response][status_code]:int} %{INT:duration_ms:int} %{GREEDYDATA:description}"
    }
  }
}



output {
  stdout {
    codec => rubydebug
  }
}
-----------

systemctl restart logstatsh
journalctl -u logstatsh -f

# now open another session and run below 
echo "2026-11-29T09:00:20Z ERROR payment 503 4100 Service temporarily unavailable" >> /var/log/myapp/app.log

```

## example - 3
```sh
sudo vim /etc/logstash/conf.d/myapp.conf
----------
input {
  file {
    path => "/var/log/myapp/app.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/myapp.sincedb"
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:log_time} %{LOGLEVEL:[log][level]} %{WORD:[service][name]} %{INT:[http][response][status_code]:int} %{INT:duration_ms:int} %{GREEDYDATA:description}"
    }
  }

  date {
    match => ["log_time", "ISO8601"]
    target => "@timestamp"
  }
}


output {
  stdout {
    codec => rubydebug
  }
}
-----------

systemctl restart logstatsh
journalctl -u logstatsh -f

# now open another session and run below 
echo "2026-11-29T09:00:20Z ERROR order 503 4100 Service temporarily unavailable" >> /var/log/myapp/app.log

```

## example - 4 
```sh

sudo vim /etc/logstash/conf.d/myapp.conf
----------
input {
  file {
    path => "/var/log/myapp/app.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/myapp.sincedb"
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:log_time} %{LOGLEVEL:[log][level]} %{WORD:[service][name]} %{INT:[http][response][status_code]:int} %{INT:duration_ms:int} %{GREEDYDATA:description}"
    }
  }

  if "_grokparsefailure" not in [tags] {

    date {
      match => ["log_time", "ISO8601"]
      target => "@timestamp"
    }

    mutate {
      add_field => {
        "[service][environment]" => "lab"
      }

      remove_field => [
        "log_time"
      ]
    }

    if [http][response][status_code] >= 500 {
      mutate {
        add_tag => ["server_error"]
      }
    } else if [http][response][status_code] >= 400 {
      mutate {
        add_tag => ["client_error"]
      }
    } else {
      mutate {
        add_tag => ["success"]
      }
    }
  }
}

output {
  stdout {
    codec => rubydebug
  }
}
-----------

echo "2002-11-29T09:00:20Z ERROR order 503 4100 Service temporarily unavailable" >> /var/log/myapp/app.log

echo "2002-11-29T09:00:20Z ERROR order 503 sdfg 4100 a sdf  Service temporarily unavailable" >> /var/log/myapp/app.log




```
## example - 5
```sh

sudo vim /etc/logstash/conf.d/myapp.conf
----------

input {
  file {
    path => "/var/log/myapp/app.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/myapp.sincedb"
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:log_time} %{LOGLEVEL:[log][level]} %{WORD:[service][name]} %{INT:[http][response][status_code]:int} %{INT:duration_ms:int} %{GREEDYDATA:description}"
    }
  }

  if "_grokparsefailure" not in [tags] {

    date {
      match => ["log_time", "ISO8601"]
      target => "@timestamp"
    }

    mutate {
      add_field => {
        "[service][environment]" => "lab"
      }

      remove_field => ["log_time"]
    }

    if [http][response][status_code] >= 500 {
      mutate {
        add_tag => ["server_error"]
      }
    } else if [http][response][status_code] >= 400 {
      mutate {
        add_tag => ["client_error"]
      }
    } else {
      mutate {
        add_tag => ["success"]
      }
    }
  }
}

output {
  if "_grokparsefailure" in [tags] or "_dateparsefailure" in [tags] {
    elasticsearch {
      hosts => ["https://172.16.30.240:9200"]
      user => "elastic"
      password => "${ES_PWD}"

      ssl_certificate_authorities => [
        "/etc/logstash/certs/http_ca.crt"
      ]

      index => "myapp-invalid"
      ilm_enabled => false
      data_stream => false
    }
  } else {
    elasticsearch {
      hosts => ["https://172.16.30.240:9200"]
      user => "elastic"
      password => "${ES_PWD}"

      ssl_certificate_authorities => [
        "/etc/logstash/certs/http_ca.crt"
      ]

      index => "myapp-logs-%{+YYYY.MM.dd}"
      ilm_enabled => false
      data_stream => false
    }
  }

  stdout {
    codec => rubydebug
  }
}
-------


# Append successful and failed application events
cat >> /var/log/myapp/app.log << 'EOF'
2026-11-29T10:00:00Z INFO payment 200 120 Payment completed
2026-11-29T10:00:05Z ERROR payment 500 3500 Payment gateway failed
2026-11-29T10:00:10Z WARN auth 403 450 Access denied
2026-11-29T10:00:15Z INFO order 201 180 Order created
2026-11-29T10:00:20Z ERROR order 503 4200 Order service unavailable
EOF


cat >> /var/log/myapp/app.log << 'EOF'
2026-11-30T10:00:00Z INFO payment 200 120 Payment completed
2026-11-30T10:00:05Z ERROR payment 500 3500 Payment gateway failed
2026-11-30T10:00:10Z WARN auth 403 450 Access denied
2026-11-30T10:00:15Z INFO order 201 180 Order created
2026-11-30T10:00:20Z ERROR order 503 4200 Order service unavailable
EOF


# Append an invalid log line
echo "INVALID LOG FORMAT TEST" >> /var/log/myapp/app.log

```

![alt text](image.png)

## automatic reload in logstash when pipeline changed
```sh
vim /etc/logstash/logstash.yml
-----
config.reload.automatic: true
config.reload.interval: 3s
-----
systemctl restart logstash
```



## example - 6 -multiple pipeline
```sh
# Understanding Multiple Pipelines
# imagin you have to service(Payment, Authentication)


# Create directories for both applications
sudo mkdir -p /var/log/payment /var/log/auth

# Create log files
sudo touch /var/log/payment/payment.log
sudo touch /var/log/auth/auth.log

# Grant read access to Logstash
sudo chmod 755 /var/log/payment /var/log/auth
sudo chmod 644 /var/log/payment/payment.log /var/log/auth/auth.log


# Generate payment logs
for i in {1..10}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') INFO Payment transaction $i" \
    | sudo tee -a /var/log/payment/payment.log > /dev/null
done

# Generate authentication logs
for i in {1..5}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') ERROR Login failed attempt $i" \
    | sudo tee -a /var/log/auth/auth.log > /dev/null
done



# Create a directory for pipeline configurations
sudo mkdir -p /etc/logstash/pipelines.d

# Create the payment pipeline
sudo vim /etc/logstash/pipelines.d/payment.conf
-------
input {
  file {
    path => "/var/log/payment/payment.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/payment.sincedb"
  }
}

filter {
  mutate {
    add_field => {
      "application" => "payment"
    }
  }
}

output {
  file {
    path => "/var/log/payment/processed.log"
    codec => json_lines
  }
}

-----

# Create the authentication pipeline
sudo vim /etc/logstash/pipelines.d/auth.conf
-------
input {
  file {
    path => "/var/log/auth/auth.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/auth.sincedb"
  }
}

filter {
  mutate {
    add_field => {
      "application" => "authentication"
    }
  }
}

output {
  file {
    path => "/var/log/auth/processed.log"
    codec => json_lines
  }
}

-------



# Edit Logstash pipeline definitions
sudo vim /etc/logstash/pipelines.yml
--------
- pipeline.id: payment
  path.config: "/etc/logstash/pipelines.d/payment.conf"
  pipeline.workers: 2
  pipeline.batch.size: 125

- pipeline.id: authentication
  path.config: "/etc/logstash/pipelines.d/auth.conf"
  pipeline.workers: 1
  pipeline.batch.size: 50
--------

# Create output files with suitable ownership
sudo touch /var/log/payment/processed.log
sudo touch /var/log/auth/processed.log

# Allow Logstash to write processed events
sudo chown logstash:logstash \
  /var/log/payment/processed.log \
  /var/log/auth/processed.log



sudo systemctl restart logstash



# Generate payment logs
for i in {1..10}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') INFO Payment transaction $i" \
    | sudo tee -a /var/log/payment/payment.log > /dev/null
done

# Generate authentication logs
for i in {1..5}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') ERROR Login failed attempt $i" \
    | sudo tee -a /var/log/auth/auth.log > /dev/null
done


```


## logstash api
```sh

# Display all pipelines
curl -s http://localhost:9600/_node/pipelines?pretty

# Display Payment pipeline statistics
curl -s http://localhost:9600/_node/stats/pipelines/payment?pretty

# Display Authentication pipeline statistics
curl -s http://localhost:9600/_node/stats/pipelines/authentication?pretty

# attention to event.out and event.in


```



## example simulate failed in multiple pipeline
```sh
# Understanding Multiple Pipelines
# imagin you have to service(Payment, Authentication)


# Create directories for both applications
sudo mkdir -p /var/log/payment /var/log/auth

# Create log files
sudo touch /var/log/payment/payment.log
sudo touch /var/log/auth/auth.log

# Grant read access to Logstash
sudo chmod 755 /var/log/payment /var/log/auth
sudo chmod 644 /var/log/payment/payment.log /var/log/auth/auth.log


# Generate payment logs
for i in {1..10}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') INFO Payment transaction $i" \
    | sudo tee -a /var/log/payment/payment.log > /dev/null
done

# Generate authentication logs
for i in {1..5}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') ERROR Login failed attempt $i" \
    | sudo tee -a /var/log/auth/auth.log > /dev/null
done



# Create a directory for pipeline configurations
sudo mkdir -p /etc/logstash/pipelines.d

# Create the payment pipeline
sudo vim /etc/logstash/pipelines.d/payment.conf
-------
input {
  file {
    path => "/var/log/payment/payment.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/payment.sincedb"
  }
}

filter {
  mutate {
    add_field => {
      "application" => "payment"
    }
  }
}

output {
  elasticsearch {
    hosts => ["http://127.0.0.1:19200"]
    index => "payment-test"
    ilm_enabled => false
    data_stream => false
  }
}

-----

# Create the authentication pipeline
sudo vim /etc/logstash/pipelines.d/auth.conf
-------
input {
  file {
    path => "/var/log/auth/auth.log"
    start_position => "beginning"
    sincedb_path => "/var/lib/logstash/auth.sincedb"
  }
}

filter {
  mutate {
    add_field => {
      "application" => "authentication"
    }
  }
}

output {
  file {
    path => "/var/log/auth/processed.log"
    codec => json_lines
  }
}

-------



# Edit Logstash pipeline definitions
sudo vim /etc/logstash/pipelines.yml
--------
- pipeline.id: payment
  path.config: "/etc/logstash/pipelines.d/payment.conf"
  pipeline.workers: 2
  pipeline.batch.size: 125

- pipeline.id: authentication
  path.config: "/etc/logstash/pipelines.d/auth.conf"
  pipeline.workers: 1
  pipeline.batch.size: 50
--------

# Create output files with suitable ownership
sudo touch /var/log/payment/processed.log
sudo touch /var/log/auth/processed.log

# Allow Logstash to write processed events
sudo chown logstash:logstash \
  /var/log/payment/processed.log \
  /var/log/auth/processed.log



sudo systemctl restart logstash



# Generate payment logs
for i in {1..10}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') INFO Payment transaction $i" \
    | sudo tee -a /var/log/payment/payment.log > /dev/null
done

# Generate authentication logs
for i in {1..5}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') ERROR Login failed attempt $i" \
    | sudo tee -a /var/log/auth/auth.log > /dev/null
done

```



## enable Persistant Queue (PQ)
```sh

sudo vim /etc/logstash/pipelines.yml
----------
- pipeline.id: payment
  path.config: "/etc/logstash/pipelines.d/payment.conf"
  pipeline.workers: 1
  pipeline.batch.size: 20
  queue.type: persisted
  queue.max_bytes: 256mb

- pipeline.id: authentication
  path.config: "/etc/logstash/pipelines.d/auth.conf"
  pipeline.workers: 1
  pipeline.batch.size: 20
  queue.type: memory
--------------

systemctl restart logstatsh

# Generate payment logs
for i in {1..10}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') INFO Payment transaction $i" \
    | sudo tee -a /var/log/payment/payment.log > /dev/null
done

# Generate authentication logs
for i in {1..5}; do
  echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ') ERROR Login failed attempt $i" \
    | sudo tee -a /var/log/auth/auth.log > /dev/null
done


# where queue stored
ls -lah /var/lib/logstash/queue/

```

## Dead Letter Queue (DLQ)
```sh


```



## example - 10 - connect filebeat to logstash
```sh
# on server which filebeat installed

vim /etc/filebeat/filebeat.yml
-----------
#output.elasticsearch:
#  hosts: ["https://localhost:9200"]

output.logstash:
  hosts: ["172.16.30.242:5044"]

--------------



# on logstash server
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash create
sudo /usr/share/logstash/bin/logstash-keystore --path.settings /etc/logstash add ES_PWD


vim /etc/logstash/pipelines.d/filebeat.conf
----------
input {
  beats {
    port => 5044
  }
}

output {
  elasticsearch {
    hosts => ["https://172.16.30.242:9200"]
    user => "elastic"
    password => "${ES_PWD}"
    ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
    index => "logstash-test-%{+YYYY.MM.dd}"
  }
  stdout {
    codec => rubydebug {
      metadata => true
    }
  }
}
--------------





sudo vim /etc/logstash/pipelines.yml
----------
- pipeline.id: filebeat
  path.config: "/etc/logstash/pipelines.d/filebeat.conf"
  pipeline.workers: 1
  pipeline.batch.size: 20
---------



# on server which you have filebeat
# Create the application log directory
sudo mkdir -p /var/log/filebeat-lab

# Create the application log file
sudo touch /var/log/filebeat-lab/app.log



# on filebeat 
vim /etc/filebeat/filebeat.yml
-----
filebeat.inputs:
- type: filestream
  id: filebeat-lab
  enabled: true
  paths:
    - /var/log/filebeat-lab/app.log
  fields:
    application: payment
  fields_under_root: true
-----

# Validate Filebeat configuration
sudo filebeat test config -e

# Test Filebeat output connectivity
sudo filebeat test output

# Restart Filebeat
sudo systemctl restart filebeat

# Append sample application logs
cat >> /var/log/filebeat-lab/app.log << 'EOF'
2026-12-02T10:00:00Z INFO Payment completed
2026-12-02T10:00:05Z ERROR Database connection failed
2026-12-02T10:00:10Z WARN High response time
2026-12-02T10:00:15Z INFO Order created
2026-12-02T10:00:20Z ERROR Payment gateway unavailable
EOF


# Append sample application logs
cat >> /var/log/filebeat-lab/app.log << 'EOF'
2025-12-02T10:00:00Z INFO Payment completed
2025-12-02T10:00:05Z ERROR Database connection failed
2026-12-02T10:00:10Z WARN High response time
2026-12-02T10:00:15Z INFO Order created
2026-12-02T10:00:20Z ERROR Payment gateway unavailable
EOF



chown -R logstash: /etc/logstash/

sudo journalctl -u logstash -f


# on filebeat server
sudo systemctl enable --now logstash
sudo systemctl restart filebeat
sudo filebeat test output



# now go to dashboard and see the dashboard is empty






# solution
vim /etc/logstash/conf.d/beats.conf
---------

input {
  beats {
    port => 5044
  }
}

output {
  if [@metadata][pipeline] {
    elasticsearch {
      hosts => ["https://localhost:9200"]
      user => "elastic"
      password => "${ES_PWD}"
      ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
      index => "%{[@metadata][beat]}-%{[@metadata][version]}"
      action => "create"
      pipeline => "%{[@metadata][pipeline]}"
    }
  } else {
    elasticsearch {
      hosts => ["https://localhost:9200"]
      user => "elastic"
      password => "${ES_PWD}"
      ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
      index => "%{[@metadata][beat]}-%{[@metadata][version]}"
      action => "create"
    }
  }
}
---------


sudo -u logstash /usr/share/logstash/bin/logstash --path.settings /etc/logstash -t
sudo systemctl restart logstash


# now see the dashboards
```


## grok
https://grokdebugger.com/
https://inventivehq.com/tools/developer/grok-pattern-builder
```sh
#log
192.168.1.10 admin 200

#grok pattern
%{IP:client.ip} %{WORD:user.name} %{NUMBER:http.response.status_code:int}


##########################
# log
client=172.16.30.241 domain=epr.elastic.co status=NOERROR

# grok pattern
client=%{IP:client.ip} domain=%{HOSTNAME:dns.question.name} status=%{WORD:dns.response_code}

##########################

# log
2026-11-02 09:30:15 client=192.168.1.50 domain=mail.google.com type=AAAA status=NOERROR

# grok pattern
^%{TIMESTAMP_ISO8601:timestamp} client=%{IP:client.ip} domain=%{HOSTNAME:dns.question.name} type=%{WORD:dns.question.type} status=%{WORD:dns.response_code}$

############################
#log
user=admin ip=192.168.1.20 status=failed

# grok pattern
user=%{WORD:user.name} ip=%{IP:source.ip} status=%{WORD:event.outcome}


#############################
#log
client=10.10.20.5 domain=google.com type=AAAA

client=%{IP:client.ip} domain=%{HOSTNAME:dns.question.name} type=%{WORD:dns.question.type}


############################
# log
2026-11-02T10:25:30Z 192.168.1.15 GET /login 404
2026-11-02T10:25:30Z 10.10.10.5 POST /update 500
2026-11-02T10:25:30Z 172.19.15.1 PUT /test 200

%{TIMESTAMP_ISO8601:timestamp} %{IP:client.ip} %{WORD:http.request.method} %{URIPATH:url.path} %{INT:http.response.status_code:int}

##########################
#log
ERROR user authentication failed for ali reza

%{LOGLEVEL:log.level} %{GREEDYDATA:message}

##########################
#log
src=172.16.1.10 dst=8.8.8.8 port=53 action=ALLOW

src=%{IP:source.ip} dst=%{IP:destination.ip} port=%{INT:destination.port:int} action=%{WORD:event.action}


##########################
# log
02-Nov-2026 10:35:22.456 client=172.16.30.241 port=53122 query=mail.google.com type=AAAA status=NOERROR

%{MONTHDAY:day}-%{MONTH:month}-%{YEAR:year} %{TIME:time} client=%{IP:client.ip} port=%{INT:client.port:int} query=%{HOSTNAME:dns.question.name} type=%{WORD:dns.question.type} status=%{WORD:dns.response_code}



##########################
#log
02-Nov-2026 07:56:09.413 queries: info: client @0x7f2904012b98 172.16.30.241#57808 (epr.elastic.co): query: epr.elastic.co IN AAAA + (172.16.30.241)

#grok

%{MONTHDAY:day}-%{MONTH:month}-%{YEAR:year} %{TIME:time} %{WORD:log.category}: %{LOGLEVEL:log.level}: client %{NOTSPACE:client.id} %{IP:client.ip}#%{INT:client.port:int} \(%{HOSTNAME:client.name}\): query: %{HOSTNAME:dns.question.name} IN %{WORD:dns.question.type} %{NOTSPACE:dns.flags} \(%{IP:server.ip}\)

##########################
#log
2026-11-02T11:15:30Z FW01 src=10.20.30.40:54321 dst=8.8.8.8:53 proto=UDP action=ALLOW

#grok
%{TIMESTAMP_ISO8601:@timestamp} %{HOSTNAME:host.name} src=%{IP:source.ip}:%{INT:source.port:int} dst=%{IP:destination.ip}:%{INT:destination.port:int} proto=%{WORD:network.transport} action=%{WORD:event.action}

##########################
#log
2026-11-02 12:45:33.125 ERROR [auth-service] user=ali.reza ip=192.168.10.15 message=Authentication failed due to invalid password

%{TIMESTAMP_ISO8601:@timestamp} %{LOGLEVEL:log.level} \[%{DATA:service.name}\] user=%{NOTSPACE:user.name} ip=%{IP:source.ip} message=%{GREEDYDATA:message}


```


## example-2 use multiple pipeline
```sh



vim app.sh
----
#!/bin/bash
LOG_FILE="/var/log/iman-log/file.log"

mkdir -p "$(dirname "$LOG_FILE")"

while true; do

    TIMESTAMP=$(date -Iseconds)

    case $((RANDOM % 6)) in
        0)
            LEVEL="INFO"
            SERVICE="auth"
            JSON='{"event":"login_success","username":"admin","source_ip":"192.168.1.10"}'
            ;;
        1)
            LEVEL="WARN"
            SERVICE="auth"
            JSON='{"event":"login_failed","username":"jack","source_ip":"192.168.1.20"}'
            ;;
        2)
            LEVEL="ERROR"
            SERVICE="database"
            JSON='{"event":"connection_failed","database":"mysql","retry":3}'
            ;;
        3)
            LEVEL="INFO"
            SERVICE="api"
            JSON="{\"method\":\"GET\",\"status\":200,\"response_time_ms\":$((RANDOM % 500))}"
            ;;
        4)
            LEVEL="DEBUG"
            SERVICE="system"
            JSON="{\"cpu_percent\":$((RANDOM % 100)),\"memory_percent\":$((RANDOM % 100))}"
            ;;
        5)
            LEVEL="ERROR"
            SERVICE="payment"
            JSON="{\"event\":\"transaction_failed\",\"amount\":$((RANDOM % 1000)),\"reason\":\"timeout\"}"
            ;;
    esac

    echo "$TIMESTAMP $LEVEL [$SERVICE] $JSON" >> "$LOG_FILE"

    sleep 2

done
----

bash app.sh



vim /etc/filebeat/filebeat.yml
----
- type: filestream
  id: iman-log
  enabled: true
  fields:
    app: myapp
  paths:
    - /var/log/iman-log/file.log
-----



vim /etc/logstash/pipelines.d/router.conf
---------
input {
  beats {
    port => 5044
  }
}

output {
  if [fields][app] == "myapp" {
    pipeline { send_to => ["myapp"] }
  } else {
    pipeline { send_to => ["modules"] }
  }
}
---------


vim /etc/logstash/pipelines.d/myapp.conf
-------
input {
  pipeline { address => "myapp" }
}

filter {
  grok {
    match => { "message" => "%{TIMESTAMP_ISO8601:log_time} %{LOGLEVEL:level} \[%{WORD:service}\] %{GREEDYDATA:json_part}" }
  }

  json {
    source => "json_part"
    target => "data"
  }

  date {
    match => ["log_time", "ISO8601"]
    remove_field => ["log_time"]
  }

  if [level] == "ERROR" {
    mutate { add_tag => ["alert"] }
  }

  mutate {
    remove_field => ["json_part", "log_time"]
  }
}

output {
  elasticsearch {
    hosts => ["https://localhost:9200"]
    user => "elastic"
    password => "${ES_PWD}"
    ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
    index => "myapp-%{+YYYY.MM.dd}"
  }
}
-------


vim /etc/logstash/pipelines.d/modules.conf
-----------
input {
  pipeline { address => "modules" }
}

output {
  if [@metadata][pipeline] {
    elasticsearch {
      hosts => ["https://localhost:9200"]
      user => "elastic"
      password => "${ES_PWD}"
      ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
      index => "%{[@metadata][beat]}-%{[@metadata][version]}"
      action => "create"
      pipeline => "%{[@metadata][pipeline]}"
    }
  } else {
    elasticsearch {
      hosts => ["https://localhost:9200"]
      user => "elastic"
      password => "${ES_PWD}"
      ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
      index => "%{[@metadata][beat]}-%{[@metadata][version]}"
      action => "create"
    }
  }
}
------------




vim /etc/logstash/pipelines.yml
---------
# remove and replace with below config
- pipeline.id: router
  path.config: "/etc/logstash/pipelines.d/router.conf"

- pipeline.id: myapp
  path.config: "/etc/logstash/pipelines.d/myapp.conf"

- pipeline.id: modules
  path.config: "/etc/logstash/pipelines.d/modules.conf"


--------

chown -R logstash: /etc/logstash/


```

## example-3- index partitioning by date
```sh

sudo mkdir -p /var/log/nginx-test
cp  access.log /var/log/nginx-test/access.log
wc -l /var/log/nginx-test/access.log




vim /etc/filebeat/filebeat.yml
------
- type: filestream
  id: nginx-test
  enabled: true
  paths:
    - /var/log/nginx-test/access.log
  fields:
    app: nginx

------

# on logstash server
vim /etc/logstash/pipelines.d/router.conf
--------
output {
  if [fields][app] == "myapp" {
    pipeline { send_to => ["myapp"] }
  } else if [fields][app] == "nginx" {
    pipeline { send_to => ["nginx"] }
  } else {
    pipeline { send_to => ["modules"] }
  }
}
--------


vim /etc/logstash/pipelines.d/nginx.conf
--------

input {
  pipeline { address => "nginx" }
}

filter {
  grok {
    match => { "message" => '%{IPORHOST:client_ip} - %{NOTSPACE:remote_user} \[%{HTTPDATE:log_time}\] "%{WORD:method} %{NOTSPACE:request} HTTP/%{NUMBER:http_version}" %{NUMBER:status:int} %{NUMBER:bytes:int} "%{DATA:referrer}" "%{DATA:http_agent}"' }
  }

  date {
    match => ["log_time", "dd/MMM/yyyy:HH:mm:ss Z"]
    remove_field => ["log_time"]
  }

  if [status] >= 500 {
    mutate { add_tag => ["server_error"] }
  }
}

output {
  elasticsearch {
    hosts => ["https://localhost:9200"]
    user => "elastic"
    password => "${ES_PWD}"
    ssl_certificate_authorities => ["/etc/logstash/certs/http_ca.crt"]
    index => "nginx-%{+YYYY.MM.dd}"
  }
}

--------

vim /etc/logstash/pipelines.yml
----
- pipeline.id: router
  path.config: "/etc/logstash/pipelines.d/router.conf"

- pipeline.id: myapp
  path.config: "/etc/logstash/pipelines.d/myapp.conf"

- pipeline.id: modules
  path.config: "/etc/logstash/pipelines.d/modules.conf"

- pipeline.id: nginx
  path.config: "/etc/logstash/pipelines.d/nginx.conf"

-----
sudo -u logstash /usr/share/logstash/bin/logstash --path.settings /etc/logstash -t -f /etc/logstash/pipelines.d/nginx.conf
sudo systemctl restart logstash



# on filebeat server
sudo filebeat test config
sudo systemctl restart filebeat


curl -k -u elastic "https://localhost:9200/_cat/indices/nginx-*?v&s=index&h=index,docs.count"


# you can see the Indices
# now create dataview and go to discover 

```
## example - 4 - csv to json
```sh

sudo mkdir -p /var/lib/logstash/lab/input
sudo mkdir -p /var/lib/logstash/lab/output

sudo chown -R logstash:logstash /var/lib/logstash/lab
sudo chmod -R 750 /var/lib/logstash/lab



vim /var/lib/logstash/lab/input/employees.csv
------------
id,name,department,salary
101,Ali,Network,35000000
102,Reza,Software,45000000
103,Sara,Security,60000000
------------




vim /etc/logstash/pipelines.yml
----------
- pipeline.id: employees-csv
  path.config: "/etc/logstash/conf.d/employees.conf"
  pipeline.workers: 1

- pipeline.id: application-logs
  path.config: "/etc/logstash/conf.d/application.conf"
  pipeline.workers: 4

- pipeline.id: network-syslog
  path.config: "/etc/logstash/conf.d/syslog.conf"
  pipeline.workers: 2
-------------



vim /etc/logstash/conf.d/employees.conf
-------------
input {
  file {
    path => "/var/lib/logstash/lab/input/employees.csv"
    mode => "read"
    sincedb_path => "/dev/null"
    file_completed_action => "log"
    file_completed_log_path => "/var/lib/logstash/lab/output/completed-files.log"

  }
}

filter {
  csv {
    separator => ","
    skip_header => true
    columns => ["id", "name", "department", "salary"]
  }

  mutate {
    convert => {
      "id" => "integer"
      "salary" => "integer"
    }

    uppercase => ["department"]

    add_field => {
      "company" => "MyCompany"
    }

    remove_field => [
      "message",
      "@version",
      "host",
      "log",
      "event"
    ]
  }
}

output {
  file {
    path => "/var/lib/logstash/lab/output/employees.json"
    codec => json_lines
  }
}

-------------

```
## example - 5 - read from tcp 
```sh

vim /etc/logstash/pipelines.yml
-------------
- pipeline.id: application-logs
  path.config: "/etc/logstash/conf.d/application.conf"
  pipeline.workers: 4

-------------

vim /etc/logstash/conf.d/application.conf
----------
input {
  tcp {
    port => 5000
    codec => line
  }
}

filter {
  grok {
    match => {
      "message" => "%{TIMESTAMP_ISO8601:log_time} %{LOGLEVEL:level} %{WORD:service} %{GREEDYDATA:description}"
    }
  }

  date {
    match => ["log_time", "ISO8601"]
  }
}

output {
  if "_grokparsefailure" in [tags] {
    file {
      path => "/var/lib/logstash/lab/output/invalid.log"
      codec => json_lines
    }
  } else if [level] == "ERROR" {
    file {
      path => "/var/lib/logstash/lab/output/errors.log"
      codec => json_lines
    }
  } else {
    file {
      path => "/var/lib/logstash/lab/output/application.log"
      codec => json_lines
    }
  }

  stdout {
    codec => rubydebug
  }
}
---------





```

## example 6 - read from http and call a webhook
```sh
vim /etc/logstash/pipelines.yml
---------
- pipeline.id: employees-csv
  path.config: "/etc/logstash/conf.d/employees.conf"
  pipeline.workers: 1

- pipeline.id: application-logs
  path.config: "/etc/logstash/conf.d/application.conf"
  pipeline.workers: 4

- pipeline.id: http-n8n
  path.config: "/etc/logstash/conf.d/http-n8n.conf"
  pipeline.workers: 2

---------






vim /etc/logstash/conf.d/http-n8n.conf
----------
input {
  http {
    port => 8080
    codec => json
  }
}

filter {
  mutate {
    add_field => {
      "source" => "logstash"
    }
  }
}

output {
  if [level] == "ERROR" {
    http {
      url => "http://192.168.132.3:5678/webhook-test/log-alert"
      http_method => "post"
      format => "json"
    }
  } else {
    file {
      path => "/var/lib/logstash/lab/output/application-http.json"
      codec => json_lines
    }
  }

  stdout {
    codec => rubydebug
  }
}
----------
systemctl restart logstash

8080

curl -X POST http://192.168.132.211:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "service": "PaymentService",
    "level": "ERROR",
    "message": "Database connection failed"
  }'



curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "service": "shopservice",
    "level": "ERROR",
    "message": "shop api not found"
  }'


curl -X POST http://192.168.132.211:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "service": "PaymentService",
    "level": "INFO",
    "message": "Payment completed successfully"
  }'

curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "service": "ApiGateway",
    "level": "WARN",
    "message": "API response time exceeded 3000ms",
    "response_time": 3500
  }'

curl -X POST http://localhost:8080 \
  -H "Content-Type: application/json" \
  -d '{
    "service": "AuthService",
    "level": "ERROR",
    "message": "Invalid authentication token",
    "status_code": 401
  }'
```

## example - 7 - syslog

```sh
vim /etc/logstash/pipelines.yml
-------
- pipeline.id: employees-csv
  path.config: "/etc/logstash/conf.d/employees.conf"
  pipeline.workers: 1

- pipeline.id: application-logs
  path.config: "/etc/logstash/conf.d/application.conf"
  pipeline.workers: 4

- pipeline.id: http-n8n
  path.config: "/etc/logstash/conf.d/http-n8n.conf"
  pipeline.workers: 2


- pipeline.id: network-syslog
  path.config: "/etc/logstash/conf.d/syslog.conf"
  pipeline.workers: 2

-------


vim /etc/logstash/conf.d/syslog.conf
----------
input {
  syslog {
    port => 5514
    ecs_compatibility => "disabled"
  }
}

output {
  file {
    path => "/var/lib/logstash/lab/output/syslog-disabled.json"
    codec => json_lines
  }

  stdout {
    codec => rubydebug
  }
}
----------

firewall-cmd --add-port=5514/tcp --per
firewall-cmd --add-port=5514/udp --per

firewall-cmd --reload
setenforce 0


# config cisco router
---------
enable
configure terminal

! Enable timestamp for log messages
service timestamps log datetime msec localtime show-timezone

! Enable remote syslog
logging on

! Set Logstash server and UDP port
logging host 192.168.132.2 transport udp port 5514

! Send informational messages and higher severity
logging trap informational

configure terminal
interface GigabitEthernet0/1
 logging event link-status
end

end
write memory

---------

```


## connect beats to redis
![alt text](img/41.png)

```sh
# install redis
vim docker-compose.yaml
-----
services:
  redis:
    image: hub.hamdocker.ir/redis:7.4-alpine
    container_name: redis
    ports:
      - "6379:6379"
    command: redis-server --requirepass MyRedis123
-----

docker compose up -d

docker ps
docker logs redis
ss -lntp | grep 6379

docker exec -it redis redis-cli --askpass
PING
keys *
TYPE mylogs
LLEN mylogs
LRANGE mylogs 0 4




#############################################################
# config filebeat
mkdir -p /var/log/redis-test

vim app.py
--------
import time
from datetime import datetime

counter = 1

while True:
    log = f"{datetime.now()} INFO Log number {counter}"

    with open("/var/log/redis-test/app.log", "a") as f:
        f.write(log + "\n")

    print(log)

    counter += 1
    time.sleep(1)

--------
python3 app.py



vim /etc/filebeat/filebeat.yml
-------
filebeat.inputs:
- type: filestream
  id: redis-test
  enabled: true
  paths:
    - /var/log/redis-test/app.log

output.redis:
  hosts: ["172.16.30.79:6379"]
  password: "MyRedis123"
  key: "mylogs"
  datatype: list
------

systemctl enable --now filebeat
systemctl restart filebeat

journalctl -u filebeat -f



docker exec -it redis redis-cli --askpass
KEYS *
TYPE mylogs
LLEN mylogs
LRANGE mylogs 0 4


# on logstash server
/usr/share/logstash/bin/logstash-plugin list --verbose | grep logstash-input-redis

vim /etc/logstash/pipelines.d/redis.conf
----------
input {
  redis {
    host => "172.16.30.79"
    port => 6379
    password => "MyRedis123"
    key => "mylogs"
    data_type => "list"
    codec => json
  }
}

output {
  elasticsearch {
    hosts => ["https://172.16.30.240:9200"]
    user => "elastic"
    password => "EMurj3nG10PFwXOjDYD_"

    ssl_certificate_authorities => [
      "/etc/logstash/certs/http_ca.crt"
    ]

    index => "redis-test"
    ilm_enabled => false
    data_stream => false
  }

  stdout {
    codec => rubydebug
  }
}
----------

vim /etc/logstash/pipelines.yml
-------
- pipeline.id: redis-test
  path.config: "/etc/logstash/pipelines.d/redis.conf"
-------

sudo -u logstash /usr/share/logstash/bin/logstash \
  --path.settings /etc/logstash -t

systemctl restart logstash


GET redis-test/_count

GET redis-test/_search
{
  "size": 10,
  "sort": [
    {
      "@timestamp": "desc"
    }
  ]
}


```


# FluentBit
## example - 1
```sh
mkdir -p fluent-bit
mkdir -p fluent-bit/config
cd fluent-bit

podman pull hub.hamdocker.ir/fluent/fluent-bit:5.2.2-amd64

vim config/fluent-bit.yaml
----------
service:
  flush: 1
  log_level: info

  storage.path: /fluent-bit/storage
  storage.sync: normal
  storage.checksum: on
  storage.max_chunks_up: 128
  storage.backlog.mem_limit: 50M

pipeline:
  inputs:
    - name: http
      listen: 0.0.0.0
      port: 9880
      storage.type: filesystem

  filters:
    - name: modify
      match: metrics
      add:
        - environment production
        - datacenter dc-01
        - source_type simulator

  outputs:
    - name: stdout
      match: "*"
      format: json_lines

    - name: es
      match: metrics
      host: 192.168.1.100
      port: 9200
      http_user: elastic
      http_passwd: "${ES_PASSWORD}"
      tls: on
      tls.verify: off
      index: lab-metrics
      suppress_type_name: on
      generate_id: on

      retry_limit: no_limits
      storage.total_limit_size: 1G
----------
vim docker-compose.yaml
---------
services:
  fluent-bit:
    image: hub.hamdocker.ir/fluent/fluent-bit:5.2.2-amd64
    container_name: fluent-bit
    restart: unless-stopped

    ports:
      - "9880:9880"
    environment:
      ES_PASSWORD: "${ES_PASSWORD}"
    volumes:
      - ./config/fluent-bit.yaml:/fluent-bit/etc/fluent-bit.yaml:ro,Z
      - ./storage:/fluent-bit/storage:Z

    command: ["-c", "/fluent-bit/etc/fluent-bit.yaml"]
---------
vim .env
------
ES_PASSWORD=YourPassword
-----

tree . -a
.
├── config
│   └── fluent-bit.yaml
├── docker-compose.yaml
└── .env





podman compose up -d

curl -i -X POST http://localhost:9880/test \
  -H 'Content-Type: application/json' \
  -d '{"message":"Hello Fluent Bit"}'


curl -i -X POST http://localhost:9880/metrics \
  -H 'Content-Type: application/json' \
  -d '{
    "hostname": "web-01",
    "cpu": 85,
    "memory": 72,
    "status": "online"
  }'

curl -i -X POST http://localhost:9880/security \
  -H 'Content-Type: application/json' \
  -d '{
    "hostname": "linux-01",
    "username": "root",
    "source_ip": "192.168.10.20",
    "action": "ssh_login",
    "status": "failed"
  }'


python3 -m venv venv
source venv/bin/activate
pip install requests

vim app.py
------------------
import requests
import random
import time
from datetime import datetime, timezone

URL = "http://localhost:9880/metrics"

servers = [
    "web-01",
    "web-02",
    "db-01",
    "db-02",
    "proxy-01"
]

while True:

    data = {
        "@timestamp": datetime.now(timezone.utc).isoformat(),
        "hostname": random.choice(servers),
        "cpu": random.randint(5, 100),
        "memory": random.randint(10, 100),
        "disk": random.randint(20, 95),
        "status": random.choices(
            ["online", "offline"],
            weights=[95, 5]
        )[0]
    }

    try:
        response = requests.post(URL, json=data, timeout=5)
        response.raise_for_status()

        print(response.status_code, data)

    except requests.exceptions.RequestException as e:
        print(f"Error: {e}")

    time.sleep(1)
-------

date -u -d '@1797879612.0880582' '+%F %T.%7N %Z'


python app.py


curl -s http://localhost:2020/api/v1/metrics | jq
curl -s http://localhost:2020/api/v1/uptime | jq
curl -s http://localhost:2020/api/v1/storage | jq

curl -s http://localhost:2020/api/v1/health
curl -s http://localhost:2020/api/v1/metrics/prometheus



```


## example - 2

```sh
mkdir -p fluent-bit
mkdir -p fluent-bit/config
cd fluent-bit

podman pull hub.hamdocker.ir/fluent/fluent-bit:5.2.2-amd64

vim config/fluent-bit.yaml
----------
service:
  flush: 1
  log_level: info

  storage.path: /fluent-bit/storage
  storage.sync: normal
  storage.checksum: on
  storage.max_chunks_up: 128
  storage.backlog.mem_limit: 50M

pipeline:
  inputs:
    - name: http
      listen: 0.0.0.0
      port: 9880
      tag: external.logs
      storage.type: filesystem

  filters:
    - name: modify
      match: external.logs
      add:
        - environment production
        - datacenter dc-01
        - source_type simulator
      remove:
        - version
        - debug
        - network
  outputs:
    - name: stdout
      match: "external.logs"
      format: json_lines

    - name: es
      match: external.logs
      upstream: /etc/fluent-bit/es-upstream.yaml
      http_user: "${ES_USERNAME}"
      http_passwd: "${ES_PASSWORD}"
      index: logs-external-default
      logstash_format: off
      write_operation: create
      suppress_type_name: on
      generate_id: on
      retry_limit: no_limits
      pipeline: external-logs-pipeline
      storage.total_limit_size: 10G
----------


vim config/es-upstream.yaml
--------
upstream_servers:
  - name: elasticsearch-cluster
    nodes:
      - name: data-node1
        host: 192.168.132.213
        port: 9200
        tls: on
        tls.verify: off

      - name: data-node2
        host: 192.168.132.214
        port: 9200
        tls: on
        tls.verify: off
        
      - name: data-node3
        host: 192.168.132.215
        port: 9200
        tls: on
        tls.verify: off
--------


vim docker-compose.yaml
---------
services:
  fluent-bit:
    image: hub.hamdocker.ir/fluent/fluent-bit:5.2.2-amd64
    container_name: fluent-bit
    restart: unless-stopped

    ports:
      - "9880:9880"
    environment:
      ES_PASSWORD: "${ES_PASSWORD}"
      ES_USERNAME: "${ES_USERNAME}"
    volumes:
      - ./config/fluent-bit.yaml:/fluent-bit/etc/fluent-bit.yaml:ro,Z
      - ./config/es-upstream.yaml:/etc/fluent-bit/es-upstream.yaml:ro,Z
      - ./storage:/fluent-bit/storage:Z
    command: ["-c", "/fluent-bit/etc/fluent-bit.yaml"]
---------
vim .env
------
ES_PASSWORD=YourPassword
ES_USERNAME=es-username
-----

tree . -a
.
├── config
│   ├── es-upstream.yaml
│   └── fluent-bit.yaml
├── docker-compose.yaml
└── .env




podman compose up -d


PUT _ilm/policy/external-logs-ilm
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "30gb",
            "max_age": "7d"
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

#   "@timestamp": "2026-12-29T19:30:45.123Z"

PUT _ingest/pipeline/external-logs-pipeline
{
  "description": "Add @timestamp if missing",
  "processors": [
    {
      "set": {
        "field": "@timestamp",
        "value": "{{{_ingest.timestamp}}}",
        "override": false
      }
    }
  ]
}



PUT _index_template/external-logs-template
{
  "index_patterns": [
    "logs-external-*"
  ],
  "priority": 500,
  "data_stream": {},
  "template": {
    "settings": {
      "index.lifecycle.name": "external-logs-ilm",
      "index.number_of_shards": 1,
      "index.number_of_replicas": 1
    },
    "mappings": {
      "dynamic": true,
      "properties": {
        "@timestamp": {
          "type": "date"
        }
      }
    }
  }
}


POST _index_template/_simulate_index/logs-external-default
PUT _data_stream/logs-external-default


curl -i -X POST http://192.168.132.211:9880 \
-H 'Content-Type: application/json' \
-d '{
  "hostname": "server0333",
  "level": "ERROR",
  "message": "Database connection failed",
  "version": "1.0",
  "debug": {
    "trace_id": "abc123"
  },
  "network": {
    "source": "192.168.1.10"
  }
}'


curl -i -X POST http://192.168.132.211:9880 \
-H 'Content-Type: application/json' \
-d '{
  "@timestamp": "2026-12-30T00:00:00.000Z",
  "hostname": "server01",
  "level": "ERROR",
  "message": "Database connection failed",
  "version": "1.0",
  "debug": {
    "trace_id": "abc123"
  },
  "network": {
    "source": "192.168.1.10"
  }
}'




PUT _security/role/filebeat_external_writer
{
  "cluster": [
    "monitor"
  ],
  "indices": [
    {
      "names": [
        "logs-external-*"
      ],
      "privileges": [
        "create_doc",
        "auto_configure"
      ]
    }
  ]
}



POST _security/user/filebeat_external
{
  "password": "YOUR_STRONG_PASSWORD",
  "roles": [
    "filebeat_external_writer"
  ],
  "full_name": "External Application Filebeat Writer",
  "enabled": true
}




# create real user for login into kibana
PUT kbn:/api/security/role/external_logs_readonly
{
  "description": "Read only access to external application logs",
  "elasticsearch": {
    "cluster": [],
    "indices": [
      {
        "names": [
          "logs-external-*"
        ],
        "privileges": [
          "read",
          "view_index_metadata"
        ]
      }
    ]
  },
  "kibana": [
    {
      "base": [
        "read"
      ],
      "feature": {
        "dev_tools": [
          "read"
        ]
      },
      "spaces": [
        "default"
      ]
    }
  ]
}

POST _security/user/external_logs_reader
{
  "password": "YOUR_STRONG_PASSWORD",
  "roles": [
    "external_logs_readonly"
  ],
  "full_name": "External Logs Read Only User",
  "enabled": true
}

```

# Examples
## Example - 1 - Read Bind9 log and sending logs to elastic without extracting date
```sh
sudo dnf install -y bind bind-utils
sudo systemctl enable --now named

vim /etc/named.conf
-----
        listen-on port 53 { 172.16.30.241; };
        allow-query     { 172.16.30.0/24; };
        recursion yes;
-----

sudo named-checkconf
echo $?
systemctl restart named

dig @172.16.30.241 yahoo.com

# enable dns query log
sudo mkdir -p /var/log/named
sudo chown named:named /var/log/named
sudo chmod 750 /var/log/named

```
![alt text](img/4.png)

```sh
vim /etc/named.conf
----------
logging {
    channel default_debug {
        file "data/named.run";
        severity dynamic;
    };

    channel query_log {
        file "/var/log/named/query.log" versions 5 size 20m;
        severity info;
        print-time yes;
        print-category yes;
        print-severity yes;
    };

    category queries {
        query_log;
    };
};
----------

sudo named-checkconf
echo $?

sudo systemctl restart named
sudo rndc querylog on


dig @172.16.30.241 yahoo.com
dig @172.16.30.241 mx yahoo.com
dig @172.16.30.241 aaa yahoo.com
dig @172.16.30.241 aaaa yahoo.com
dig @172.16.30.241 txt yahoo.com



tail -f /var/log/named/query.log



vim /etc/filebeat/filebeat.yml
----
filebeat.inputs:
# Each - is an input. Most options can be set at the input level, so
# you can use different inputs for various configurations.
# Below are the input-specific configurations.

# filestream is an input for collecting log messages from files.
- type: filestream

  # Unique ID among all inputs, an ID is required.
  id: my-filestream-id

  # Change to true to enable this input configuration.
  enabled: false

  # Paths that should be crawled and fetched. Glob based paths.
  paths:
    - /var/log/*.log
    #- c:\programdata\elasticsearch\logs\*

# DNS Query Logs
- type: filestream
  id: bind-dns-logs
  enabled: true
  paths:
    - /var/log/name*.log
  fields:
    log_type: dns
    server_role: dns
  fields_under_root: true

----

sudo filebeat test config -e

systemctl restart filebeat.service

# filter in kibana discover
log_type: dns

```
![alt text](img/5.png)


```sh

# create pipeline
PUT _ingest/pipeline/dns-query-parser
{
  "description": "Parse BIND DNS query logs",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{MONTHDAY:tmp.day}-%{MONTH:tmp.month}-%{YEAR:tmp.year} %{TIME:tmp.time} queries: %{LOGLEVEL:log.level}: client %{NOTSPACE:tmp.client_id} %{IP:client.ip}#%{NUMBER:client.port:long} \\(%{DATA:tmp.domain}\\): query: %{DATA:dns.question.name} IN %{WORD:dns.question.type} %{GREEDYDATA:dns.flags} \\(%{IP:dns.server.ip}\\)"
        ]
      }
    },
    {
      "set": {
        "field": "event.category",
        "value": ["network"]
      }
    },
    {
      "remove": {
        "field": "tmp",
        "ignore_missing": true
      }
    }
  ]
}



## simulate the pipeline

POST _ingest/pipeline/dns-query-parser/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "30-Oct-2026 11:16:45.091 queries: info: client @0x7f28fc0036a8 172.16.30.242#33687 (digikala.com): query: digikala.com IN A +E(0)K (172.16.30.241)"
      }
    }
  ]
}



# now edit filebeat.yaml
vim /etc/filebeat/filebeat.yml
---------
- type: filestream
  id: bind-dns-logs
  enabled: true
  paths:
    - /var/log/named/query.log
  fields:
    log_type: dns
    server_role: dns
  fields_under_root: true
  # add this
  pipeline: dns-query-parser
----------
systemctl restart filebeat.service

for i in {1..100}; do dig @172.16.30.241 faradars.org +short > /dev/null; done


```

![alt text](img/6.png)
![alt text](img/6.5.png)
![alt text](img/7.png)

```sh

# script for sending dns query 
vim app.sh
------
#!/bin/bash

DNS_SERVER="172.16.30.241"

DOMAINS=(
  google.com
  youtube.com
  github.com
  microsoft.com
  cloudflare.com
  amazon.com
  openai.com
  wikipedia.org
  facebook.com
  example.com
)

TYPES=(A AAAA MX TXT NS CNAME)

for i in {1..500}; do
    DOMAIN=${DOMAINS[$RANDOM % ${#DOMAINS[@]}]}
    TYPE=${TYPES[$RANDOM % ${#TYPES[@]}]}

    dig @"$DNS_SERVER" "$DOMAIN" "$TYPE" \
        +time=1 +tries=1 > /dev/null

    sleep 0.1
done

echo "500 DNS queries generated!"
------

bash app.sh

```

![alt text](img/8.png)
![alt text](img/9.png)




## Example - 1.1 - Read Bind9 log and sending logs to elastic with extracting date
```sh

sudo dnf install -y bind bind-utils
sudo systemctl enable --now named

vim /etc/named.conf
-----
        listen-on port 53 { 172.16.30.241; };
        allow-query     { 172.16.30.0/24; };
        recursion yes;
-----

sudo named-checkconf
echo $?
systemctl restart named

dig @172.16.30.241 yahoo.com

# enable dns query log
sudo mkdir -p /var/log/named
sudo chown named:named /var/log/named
sudo chmod 750 /var/log/named

```
![alt text](img/4.png)

```sh
vim /etc/named.conf
----------
logging {
    channel default_debug {
        file "data/named.run";
        severity dynamic;
    };

    channel query_log {
        file "/var/log/named/query.log" versions 5 size 20m;
        severity info;
        print-time yes;
        print-category yes;
        print-severity yes;
    };

    category queries {
        query_log;
    };
};
----------

sudo named-checkconf
echo $?

sudo systemctl restart named
sudo rndc querylog on


dig @172.16.30.241 yahoo.com
dig @172.16.30.241 mx yahoo.com
dig @172.16.30.241 aaa yahoo.com
dig @172.16.30.241 aaaa yahoo.com
dig @172.16.30.241 txt yahoo.com



tail -f /var/log/named/query.log



vim /etc/filebeat/filebeat.yml
----
filebeat.inputs:
# Each - is an input. Most options can be set at the input level, so
# you can use different inputs for various configurations.
# Below are the input-specific configurations.

# filestream is an input for collecting log messages from files.
- type: filestream

  # Unique ID among all inputs, an ID is required.
  id: my-filestream-id

  # Change to true to enable this input configuration.
  enabled: false

  # Paths that should be crawled and fetched. Glob based paths.
  paths:
    - /var/log/*.log
    #- c:\programdata\elasticsearch\logs\*

# DNS Query Logs
- type: filestream
  id: bind-dns-logs
  enabled: true
  paths:
    - /var/log/named/query.log
  fields:
    log_type: dns
    server_role: dns
  fields_under_root: true

----

sudo filebeat test config -e

systemctl restart filebeat.service

# filter in kibana discover
log_type: dns

```
![alt text](img/5.png)


```sh
# create pipeline

PUT _ingest/pipeline/dns-query-parser-1-1
{
  "description": "Parse BIND DNS query logs",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{MONTHDAY:tmp.day}-%{MONTH:tmp.month}-%{YEAR:tmp.year} %{TIME:tmp.time} queries: %{LOGLEVEL:log.level}: client %{NOTSPACE:tmp.client_id} %{IP:client.ip}#%{NUMBER:client.port:long} \\(%{DATA:tmp.domain}\\): query: %{DATA:dns.question.name} IN %{WORD:dns.question.type} %{GREEDYDATA:dns.flags} \\(%{IP:dns.server.ip}\\)"
        ]
      }
    },
{
      "set": {
        "field": "tmp.timestamp",
        "value": "{{tmp.day}}-{{tmp.month}}-{{tmp.year}} {{tmp.time}}"
      }
    },
    {
      "date": {
        "field": "tmp.timestamp",
        "formats": ["dd-MMM-yyyy HH:mm:ss.SSS"],
        "target_field": "@timestamp",
        "timezone": "Asia/Tehran"
      }
    },
    {
      "set": {
        "field": "event.category",
        "value": ["network"]
      }
    },
    {
      "remove": {
        "field": "tmp",
        "ignore_missing": true
      }
    }
  ]
}


## simulate the pipeline

POST _ingest/pipeline/dns-query-parser-1-1/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "30-Oct-2026 11:16:45.091 queries: info: client @0x7f28fc0036a8 172.16.30.242#33687 (digikala.com): query: digikala.com IN A +E(0)K (172.16.30.241)"
      }
    }
  ]
}



# now edit filebeat.yaml
vim /etc/filebeat/filebeat.yml
---------
- type: filestream
  id: bind-dns-logs
  enabled: true
  paths:
    - /var/log/named/query.log
  fields:
    log_type: dns
    server_role: dns
  fields_under_root: true
  # add this
  pipeline: dns-query-parser-1-1
----------
systemctl restart filebeat.service

for i in {1..100}; do dig @172.16.30.241 faradars.org +short > /dev/null; done


```

![alt text](img/6.png)
![alt text](img/6.5.png)
![alt text](img/7.png)

```sh

# script for sending dns query 
vim app.sh
------
#!/bin/bash

DNS_SERVER="172.16.30.241"

DOMAINS=(
  google.com
  youtube.com
  github.com
  microsoft.com
  cloudflare.com
  amazon.com
  openai.com
  wikipedia.org
  facebook.com
  example.com
)

TYPES=(A AAAA MX TXT NS CNAME)

for i in {1..500}; do
    DOMAIN=${DOMAINS[$RANDOM % ${#DOMAINS[@]}]}
    TYPE=${TYPES[$RANDOM % ${#TYPES[@]}]}

    dig @"$DNS_SERVER" "$DOMAIN" "$TYPE" \
        +time=1 +tries=1 > /dev/null

    sleep 0.1
done

echo "500 DNS queries generated!"
------

bash app.sh

```

![alt text](img/8.png)
![alt text](img/9.png)







## Example - 2 - Application Performance & API Monitoring
```sh

PUT api-monitoring
{
  "mappings": {
    "properties": {
      "@timestamp": {
        "type": "date"
      },
      "service": {
        "properties": {
          "name": {
            "type": "keyword"
          }
        }
      },
      "host": {
        "properties": {
          "name": {
            "type": "keyword"
          }
        }
      },
      "http": {
        "properties": {
          "request": {
            "properties": {
              "method": {
                "type": "keyword"
              }
            }
          },
          "response": {
            "properties": {
              "status_code": {
                "type": "integer"
              }
            }
          }
        }
      },
      "url": {
        "properties": {
          "path": {
            "type": "keyword"
          }
        }
      },
      "response_time_ms": {
        "type": "float"
      },
      "client": {
        "properties": {
          "ip": {
            "type": "ip"
          }
        }
      },
      "event": {
        "properties": {
          "outcome": {
            "type": "keyword"
          }
        }
      }
    }
  }
}


```

![alt text](img/10.png)
```sh
# python script
python3 -m venv venv
source venv/bin/activate
pip install elasticsearch==9.5.1

vim app.py

----

import os
import time
import random
from datetime import datetime, timezone
from getpass import getpass
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk

HOSTS = [
    "https://172.16.30.240:9200",
    "https://172.16.30.242:9200",
    "https://172.16.30.243:9200",
]

CA_CERT = "/etc/elasticsearch/certs/http_ca.crt"

password = os.getenv("ES_PASSWORD") or getpass("ES password: ")

es = Elasticsearch(
    HOSTS,
    basic_auth=("elastic", password),
    ca_certs=CA_CERT,
    request_timeout=20,
    retry_on_timeout=True,
    max_retries=3
)

services = {
    "payment-service": ("/api/payment", "POST"),
    "auth-service": ("/api/login", "POST"),
    "order-service": ("/api/orders", "POST"),
    "product-service": ("/api/products", "GET"),
    "notification-service": ("/api/notify", "POST"),
}

names = list(services)
counter = 0

print("Generating API monitoring events... Ctrl+C to stop.")

try:
    while True:
        documents = []
        incident = (counter // 20) % 5 == 4

        for _ in range(20):
            service = random.choice(names)
            path, method = services[service]

            # Simulate payment-service incidents
            affected = incident and service == "payment-service"
            error_rate = 0.65 if affected else 0.03
            failed = random.random() < error_rate

            status = (
                random.choice([500, 503])
                if failed else 200
            )

            latency = (
                random.uniform(1500, 4500)
                if affected
                else random.uniform(30, 350)
            )

            event = {
                "@timestamp": datetime.now(timezone.utc).isoformat(),
                "service": {"name": service},
                "host": {
                    "name": f"app-server-{random.randint(1, 5):02d}"
                },
                "http": {
                    "request": {"method": method},
                    "response": {"status_code": status}
                },
                "url": {"path": path},
                "response_time_ms": round(latency, 2),
                "client": {
                    "ip": f"192.168.10.{random.randint(10, 200)}"
                },
                "event": {
                    "outcome": "failure" if failed else "success"
                }
            }

            documents.append({
                "_index": "api-monitoring",
                "_source": event
            })

        success, _ = bulk(es, documents)
        counter += 1

        print(
            f"Batch {counter} | Sent: {success} | "
            f"Payment incident: {incident}"
        )

        time.sleep(1)

except KeyboardInterrupt:
    print("\nStopped.")

----
python app.py

GET api-monitoring/_count

# create dashboard


```



## Example - 3 - Global Security Event Monitoring & Alerting
```sh
# create index in elastic
PUT geo-security-events
{
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "geo": {
        "properties": {
          "location": { "type": "geo_point" }
        }
      },
      "country": { "type": "keyword" },
      "city": { "type": "keyword" },
      "attack_type": { "type": "keyword" },
      "severity": { "type": "keyword" }
    }
  }
}


vim geo-generator.py
----

import json
import random
import time
import ssl
import urllib.request
from getpass import getpass
from datetime import datetime, timezone
from base64 import b64encode

ES_URL = "https://172.16.30.240:9200"
CA_CERT = "/etc/elasticsearch/certs/http_ca.crt"
PASSWORD = getpass("Elasticsearch password: ")

places = [
    ("Iran", "Tehran", 35.69, 51.39),
    ("Germany", "Berlin", 52.52, 13.40),
    ("USA", "New York", 40.71, -74.00),
    ("Japan", "Tokyo", 35.67, 139.65),
    ("France", "Paris", 48.85, 2.35),
    ("UAE", "Dubai", 25.20, 55.27),
    ("UK", "London", 51.50, -0.12),
    ("India", "Mumbai", 19.07, 72.87)
]

attacks = ["Brute Force", "DDoS", "Port Scan", "Malware"]
severities = ["low", "medium", "high", "critical"]

auth = b64encode(f"elastic:{PASSWORD}".encode()).decode()
context = ssl.create_default_context(cafile=CA_CERT)

for i in range(500):
    country, city, lat, lon = random.choice(places)

    event = {
        "@timestamp": datetime.now(timezone.utc).isoformat(),
        "country": country,
        "city": city,
        "geo": {"location": {"lat": lat, "lon": lon}},
        "attack_type": random.choice(attacks),
        "severity": random.choice(severities)
    }

    request = urllib.request.Request(
        ES_URL + "/geo-security-events/_doc",
        data=json.dumps(event).encode(),
        headers={
            "Authorization": "Basic " + auth,
            "Content-Type": "application/json"
        },
        method="POST"
    )

    with urllib.request.urlopen(request, context=context) as response:
        response.read()

    print(i + 1, country, city, event["severity"])
    time.sleep(0.2)


----




```




# Index Template
### example 0
**Goal:** All indexes whose names start with `students-` should have the same settings and mappings.

```sh
PUT _index_template/students-template
{
  "index_patterns": ["students-*"],
  "priority": 100,
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1
    },
    "mappings": {
      "properties": {
        "name": {
          "type": "keyword"
        },
        "age": {
          "type": "integer"
        },
        "course": {
          "type": "keyword"
        },
        "created_at": {
          "type": "date"
        }
      }
    }
  }
}



GET _index_template/students-template


POST _index_template/_simulate_index/students-2026
POST _index_template/_simulate_index/students-2027


# create index
PUT students-2026
PUT students-2027


GET students-2026/_settings

GET students-2026/_mapping



POST students-2026/_doc/1
{
  "name": "Ali",
  "age": 25,
  "course": "Linux",
  "created_at": "2026-11-12T10:00:00Z"
}

POST students-2026/_doc/2
{
  "name": "Sara",
  "age": 30,
  "course": "Elasticsearch",
  "created_at": "2026-11-12T11:00:00Z"
}



GET students-2026/_search
{
  "query": {
    "term": {
      "course": "Linux"
    }
  }
}


```

### example 1 - Priority in index template

```sh
PUT _index_template/app-default-template
{
  "index_patterns": ["app-*"],
  "priority": 100,
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    }
  }
}



PUT _index_template/app-production-template
{
  "index_patterns": ["app-prod-*"],
  "priority": 200,
  "template": {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  }
}



PUT app-test-001

PUT app-prod-001

POST _index_template/_simulate_index/app-test-001
POST _index_template/_simulate_index/app-prod-001

GET app-test-001/_settings

GET app-prod-001/_settings


```


### example 2 
Changing an index template only affects newly created indexes. Existing indexes will remain unchanged.
```sh

PUT _index_template/test-template
{
  "index_patterns": ["test-app-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    }
  }
}


PUT test-app-001

GET test-app-001/_settings


PUT _index_template/test-template
{
  "index_patterns": ["test-app-*"],
  "template": {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1
    }
  }
}

PUT test-app-002

GET test-app-001/_settings

GET test-app-002/_settings



```



# Component Template, Index Template, Rollover, ILM, Rollover and data stream

```sh
## Component Template

PUT lab-cisco-000001
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  },
  "mappings": {
    "properties": {
      "@timestamp": {
        "type": "date"
      },
      "hostname": {
        "type": "keyword"
      },
      "source_ip": {
        "type": "ip"
      },
      "severity": {
        "type": "integer"
      },
      "message": {
        "type": "text"
      }
    }
  }
}


POST lab-cisco-000001/_doc
{
  "@timestamp": "2026-12-20T10:00:00Z",
  "hostname": "router-01",
  "source_ip": "192.168.10.50",
  "severity": 5,
  "message": "SSH login successful"
}


GET lab-cisco-000001/_settings
GET lab-cisco-000001/_mapping

# now assume you need these blow index in the future.
lab-cisco-000001
lab-cisco-000002
lab-cisco-000003
lab-cisco-000004

# Do we need to define all the Mappings and Settings again for each index?
# If we have 50 different projects and want some settings to be shared across all projects, how can we do that?


# componenet template
PUT _component_template/common-settings
{
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    }
  }
}

PUT _component_template/common-mappings
{
  "template": {
    "mappings": {
      "properties": {
        "@timestamp": {
          "type": "date"
        },
        "hostname": {
          "type": "keyword"
        },
        "message": {
          "type": "text"
        }
      }
    }
  }
}


PUT _component_template/cisco-mappings
{
  "template": {
    "mappings": {
      "properties": {
        "source_ip": {
          "type": "ip"
        },
        "severity": {
          "type": "integer"
        },
        "facility": {
          "type": "keyword"
        }
      }
    }
  }
}

```



![alt text](img/component-1.png)
```sh
## index template
PUT _index_template/cisco-template
{
  "index_patterns": ["lab-cisco-*"],
  "priority": 200,
  "composed_of": [
    "common-settings",
    "common-mappings",
    "cisco-mappings"
  ]
}

PUT lab-cisco-000002

# Is using a Component Template mandatory?

# No. We can define the settings directly inside the Index Template.
PUT _index_template/firewall-template
{
  "index_patterns": ["lab-firewall-*"],
  "priority": 200,
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    },
    "mappings": {
      "properties": {
        "source_ip": {
          "type": "ip"
        },
        "destination_ip": {
          "type": "ip"
        }
      }
    }
  }
}

PUT testlab-firewall-12
PUT lab-firewall-12



## Rollover




## Index Alias
PUT products-v1
{
  "mappings": {
    "properties": {
      "name": { "type": "text" },
      "price": { "type": "long" },
      "category": { "type": "keyword" }
    }
  }
}


POST products-v1/_doc/1
{
  "name": "Laptop",
  "price": 75000000,
  "category": "computer"
}

POST products-v1/_doc/2
{
  "name": "Mouse",
  "price": 1200000,
  "category": "accessories"
}


POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "products-v1",
        "alias": "products"
      }
    }
  ]
}


GET products/_search


GET _alias/products

GET _cat/aliases/products?v



# ILM

# Policy name:	cisco-policy
# Rollover size:	30 GB per primary shard
# Rollover age:	7 days
# Delete:	90 days after rollover


PUT _ilm/policy/cisco-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "30gb",
            "max_age": "7d"
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}


```



### example - 0
![alt text](img/ext23.png)

```sh

vim cisco-lab.py
-------
import time
import random
from datetime import datetime, timezone

while True:
    timestamp = datetime.now(timezone.utc).isoformat()
    hostname = random.choice(["router-01", "router-02"])
    message = random.choice([
        "SSH login successful",
        "SSH login failed",
        "Interface down",
        "Interface up"
    ])

    log = f"{timestamp} {hostname} {message}"

    with open("/var/log/cisco-lab.log", "a") as f:
        f.write(log + "\n")

    print(log)
    time.sleep(2)
-------


# add filestream integration to that agent
# name: cisco-lab
# Log: file path: 	/var/log/cisco-lab.log
# Dataset name: 	cisco_lab
# Namespace: 	default
# Ingest Pipeline: 	none

data_stream.dataset :"cisco_lab" 


PUT _ilm/policy/cisco-lab-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "1m"
          }
        }
      },
      "delete": {
        "min_age": "3m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}



```
![alt text](img/ilm32.png)


```sh
# change ilm check
PUT _cluster/settings
{
  "persistent": {
    "indices.lifecycle.poll_interval": "10s"
  }
}


# default setting for ilm checking
PUT _cluster/settings
{
  "persistent": {
    "indices.lifecycle.poll_interval": null
  }
}



GET _data_stream/logs-cisco_lab-default


GET _index_template/logs-cisco_lab

```
go to `logs-cisco_lab` index template
![alt text](img/ilm3.png)

go to edit and add
![alt text](img/ilm4.png)

```sh
{
  "index.lifecycle.name": "cisco-lab-policy"
}

# manuall rollover
POST logs-cisco_lab-default/_rollover



GET logs-cisco_lab-default/_ilm/explain
DELETE .ds-logs-cisco_lab-default-2026.12.21-000001



```

## example - ----------11-----

```sh
vim app.py
-------
import time
import random
from datetime import datetime, timezone

while True:
    timestamp = datetime.now(timezone.utc).isoformat()

    for device in ["cisco", "fortigate"]:
        message = random.choice([
            "Login successful",
            "Login failed",
            "Connection denied"
        ])

        with open(f"/var/log/{device}-test.log", "a") as f:
            f.write(f"{timestamp} {device} {message}\n")

    time.sleep(2)
--------


# add filestream integration
# Name:	      cisco-test	              fortigate-test
# Path:	      /var/log/cisco-test.log	  /var/log/fortigate-test.log
# Dataset:	  cisco_test	              fortigate_test
# Namespace:	default	                  default


# now create two ilm
PUT _ilm/policy/cisco-test-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "1m"
          }
        }
      },
      "delete": {
        "min_age": "3m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

##############################################

PUT _ilm/policy/fortigate-test-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "2m"
          }
        }
      },
      "delete": {
        "min_age": "5m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}


# now go to index template and change the ilm policy for each datastream
# for cisco index template change 
{
  "index.lifecycle.name": "cisco-test-policy"
}


# for fortigate index template change 
{
  "index.lifecycle.name": "fortigate-test-policy"
}



# now rollover
POST logs-cisco_test-default/_rollover
POST logs-fortigate_test-default/_rollover


GET logs-cisco_test-default/_ilm/explain
GET logs-fortigate_test-default/_ilm/explain

PUT _cluster/settings
{
  "persistent": {
    "indices.lifecycle.poll_interval": "10s"
  }
}


PUT _cluster/settings
{
  "persistent": {
    "indices.lifecycle.poll_interval": null
  }
}


```



## Example ================= 22 ===================
```sh
# service               dataset             Namespace           ILM Policy
# Cisco	                cisco_log	          network	            network-policy
# Fortigate	            fortigate_log	      network	            network-policy
# Nginx	                nginx_log	          application	        application-policy
# MySQL	                mysql_log	          database	          application-policy

vim app.py
-----
import time
import random
from datetime import datetime, timezone

while True:
    timestamp = datetime.now(timezone.utc).isoformat()

    for service in ["cisco", "fortigate", "nginx", "mysql"]:
        message = random.choice([
            "Connection successful",
            "Connection failed",
            "Access denied"
        ])

        with open(f"/var/log/{service}-prod.log", "a") as f:
            f.write(f"{timestamp} {service} {message}\n")

    time.sleep(2)
----

# Name	        Dataset	                Namespace	            Path
# cisco	        cisco_log	              network	              /var/log/cisco-prod.log
# fortigate	    fortigate_log	          network	              /var/log/fortigate-prod.log
# nginx	        nginx_log	              application	          /var/log/nginx-prod.log
# mysql	        mysql_log	              database	            /var/log/mysql-prod.log


# ILM for network 
PUT _ilm/policy/network-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "30gb",
            "max_age": "7d"
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}


# ILM for application
PUT _ilm/policy/application-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "7d"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

```
![alt text](img/ILM12.png)


```sh

{
  "index.lifecycle.name": "network-policy"
}



{
  "index.lifecycle.name": "application-policy"
}



POST logs-cisco_log-network/_rollover

POST logs-fortigate_log-network/_rollover

POST logs-nginx_log-application/_rollover

POST logs-mysql_log-database/_rollover

```

## Example ------------- 33 ----------------------
```sh


PUT _ilm/policy/haproxy-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "7d",
            "max_primary_shard_size": "30gb"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
GET _ilm/policy/haproxy-policy



# integration name
# Dataset	              haproxy_log
# Namespace	            application
# Component Template	  logs-haproxy_log@custom
# ILM Policy	          haproxy-policy

PUT _component_template/logs-haproxy_log@custom
{
  "template": {
    "settings": {
      "index.lifecycle.name": "haproxy-policy"
    }
  }
}

<type>-<dataset>@custom

# create integration in fleet
# Setting	                    Value
# Integration Name      	    haproxy-prod
# Paths	                      /var/log/haproxy-prod.log
# Dataset	                    haproxy_log
# Namespace	                  application


vim haproxy.py
------

import time
import random
from datetime import datetime, timezone

while True:
    timestamp = datetime.now(timezone.utc).isoformat()

    message = random.choice([
        "Backend connection successful",
        "Backend connection failed",
        "Backend server down"
    ])

    with open("/var/log/haproxy-prod.log", "a") as f:
        f.write(f"{timestamp} haproxy {message}\n")

    time.sleep(2)

------

GET logs-haproxy_log-application/_ilm/explain
DELETE .ds-logs-cisco_lab-default-2026.12.21-000001

```

## Example ---------------- 44 ---------------------------

```sh

# Master Node
node.roles: [master]

# Data Node
node.roles: [data_hot, data_warm, data_cold, data_content]

# Ingest Node
node.roles: [ingest, transform, ml, remote_cluster_client]

node.roles: [data, data_cold]




PUT _ilm/policy/ssh-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "7d",
            "max_primary_shard_size": "30gb"
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "readonly": {},
          "forcemerge": {
            "max_num_segments": 1
          },
          "set_priority": {
            "priority": 50
          }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "set_priority": {
            "priority": 0
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}



PUT _component_template/logs-ssh_log_monitoring@custom
{
  "template": {
    "settings": {
      "index.lifecycle.name": "ssh-policy"
    }
  }
}


# Integration Type:           custom file monitoring
# Integration Name:      	    ssh-log-monitoring
# Paths	                      /var/log/ssh-policy.log
# Dataset	                    ssh_log_monitoring
# Namespace	                  ssh






vim /opt/ssh-policy.py
----------

import json
import time
import random
from datetime import datetime, timezone

log_file = "/var/log/ssh-policy.log"

users = ["root", "admin", "iman", "backup", "monitoring"]

source_ips = [
    "192.168.10.20",
    "192.168.10.30",
    "192.168.10.40",
    "10.10.10.50",
    "10.10.10.60"
]

events = [
    ("INFO", "success", "login_success", "SSH login successful"),
    ("WARNING", "failure", "login_failed", "SSH authentication failed"),
    ("ERROR", "failure", "root_denied", "Root login denied by policy"),
    ("WARNING", "failure", "ip_blocked", "Source IP blocked by policy"),
    ("ERROR", "failure", "policy_violation", "SSH security policy violation"),
    ("INFO", "success", "disconnect", "SSH session disconnected")
]

while True:

    level, outcome, action, message = random.choice(events)

    log = {
        "@timestamp": datetime.now(timezone.utc).isoformat(),
        "log.level": level,
        "event.outcome": outcome,
        "event.action": action,
        "user.name": random.choice(users),
        "source.ip": random.choice(source_ips),
        "destination.port": 22,
        "service.name": "ssh",
        "rule.name": "ssh-policy",
        "message": message
    }

    with open(log_file, "a") as f:
        f.write(json.dumps(log) + "\n")

    print(json.dumps(log))

    time.sleep(3)

---------


data_stream.dataset:"ssh_log_monitoring"  



```


### example - 1
```sh
mkdir -p /var/log/myapp
cat > /var/log/myapp/app.log << 'EOF'
2026-11-08T20:30:00 INFO module=auth user=ali ip=10.0.0.5 msg=login success
2026-11-08T20:30:05 DEBUG module=cache user=ali ip=10.0.0.5 msg=cache hit
2026-11-08T20:31:10 WARN module=payment user=sara ip=10.0.0.8 msg=payment slow
2026-11-08T20:32:00 ERROR module=db user=reza ip=10.0.0.9 msg=connection failed
java.sql.SQLException: Connection refused
    at com.myapp.db.Pool.connect(Pool.java:42)
    at com.myapp.Main.run(Main.java:10)
EOF

# create ILM (Configure ILM to create a new index daily or whenever the index size exceeds 10 GB.)
PUT _ilm/policy/myapp-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "1d",
            "max_primary_shard_size": "10gb"
          }
        }
      },
      "delete": {
        "min_age": "7d",
        "actions": { "delete": {} }
      }
    }
  }
}


# create ingest pipeline
PUT _ingest/pipeline/myapp-pipeline
{
  "description": "Parse myapp logs",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{TIMESTAMP_ISO8601:log_time} %{LOGLEVEL:log.level} module=%{WORD:app.module} user=%{USERNAME:user.name} ip=%{IP:source.ip} msg=%{GREEDYDATA:app.msg}"
        ]
      }
    },
    {
      "date": {
        "field": "log_time",
        "formats": ["ISO8601"],
        "timezone": "Asia/Tehran",
        "target_field": "@timestamp"
      }
    },
    {
      "remove": { "field": "log_time" }
    }
  ],
  "on_failure": [
    {
      "set": {
        "field": "error.message",
        "value": "{{ _ingest.on_failure_message }}"
      }
    }
  ]
}
# test the pipeline
POST _ingest/pipeline/myapp-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "2026-11-08T20:31:10 WARN module=payment user=sara ip=10.0.0.8 msg=payment slow"
      }
    }
  ]
}


## create index template
PUT _index_template/myapp-template
{
  "index_patterns": ["logs-myapp-*"],
  "data_stream": {},
  "priority": 200,
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "myapp-policy"
    },
    "mappings": {
      "properties": {
        "@timestamp":          { "type": "date" },
        "message":             { "type": "text" },
        "log.level":           { "type": "keyword" },
        "app.module":          { "type": "keyword" },
        "app.msg":             { "type": "text" },
        "user.name":           { "type": "keyword" },
        "source.ip":           { "type": "ip" },
        "service.environment": { "type": "keyword" }
      }
    }
  }
}


vim /etc/filebeat/filebeat.yml
-----
- type: filestream
  id: myapp-logs
  paths:
    - /var/log/myapp/*.log

  # Only for this input
  index: "logs-myapp-default"
  pipeline: "myapp-pipeline"

  parsers:
    - multiline:
        type: pattern
        pattern: '^\d{4}-\d{2}-\d{2}T'
        negate: true
        match: after

  processors:
    - drop_event:
        when:
          regexp:
            message: '^\S+ DEBUG '
    - add_fields:
        target: service
        fields:
          environment: production


setup.kibana:

  # Kibana Host
  # Scheme and port can be left out and will be set to the default (http and 5601)
  # In case you specify and additional path, the scheme is required: http://localhost:5601/path
  # IPv6 addresses should always be defined as: https://[2001:db8::1]:5601
  #host: "localhost:5601"

  # Kibana Space ID
  # ID of the Kibana Space into which the dashboards should be loaded. By default,
  # the Default Space will be used.
  #space.id:
  host: "https://172.16.30.241:5601"
  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
  ssl.verification_mode: none



output.elasticsearch:
  # Array of hosts to connect to.
  hosts: ["https://172.16.30.240:9200"]

  # Performance preset - one of "balanced", "throughput", "scale",
  # "latency", or "custom".
  #preset: balanced

  # Protocol - either `http` (default) or `https`.

  protocol: "https"

  # Authentication credentials - either API key or username/password.
  #api_key: "id:api_key"
  username: "elastic"
  password: "EMurj3nG10PFwXOjDYD_"
  ssl.verification_mode: none


-----

# ^       start of line
# \S+     one or more non-space chars  -> 2026-11-08T20:30:05
# (space)
# DEBUG   the word DEBUG
# (space)


filebeat setup -e
systemctl restart filebeat



GET _data_stream/logs-myapp-default


cat >> /var/log/myapp/app.log << 'EOF'
2026-12-21T22:30:00 INFO module=auth user=ali ip=10.0.0.5 msg=login success
2026-12-21T22:30:10 DEBUG module=cache user=ali ip=10.0.0.5 msg=cache hit
2026-12-21T22:30:20 INFO module=config user=admin ip=10.0.0.1 msg=DEBUG mode enabled
2026-12-21T22:31:00 ERROR module=db user=reza ip=10.0.0.9 msg=connection failed
java.sql.SQLException: Connection refused
    at com.myapp.db.Pool.connect(Pool.java:42)
    at com.myapp.Main.run(Main.java:10)
2026-12-21T22:31:30 WARN module=payment user=sara.k ip=192.168.1.20 msg=payment took 5 seconds
2026-12-21T22:32:00 INFO module=auth user=ali msg=logout
2026-12-21T22:32:30 ERROR module=api user=hamid ip=999.1.1.1 msg=bad request
EOF


service.environment :"production"

```

### example - 2

```sh
# create ILM
PUT _ilm/policy/shop-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": { "max_age": "1d" }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": { "delete": {} }
      }
    }
  }
}


# create pipeline
PUT _ingest/pipeline/shop-pipeline
{
  "processors": [
    {
      "date": {
        "field": "time",
        "formats": ["ISO8601"],
        "timezone": "Asia/Tehran",
        "target_field": "@timestamp"
      }
    },
    {
      "remove": { "field": "time" }
    }
  ],
  "on_failure": [
    {
      "set": {
        "field": "error.message",
        "value": "{{ _ingest.on_failure_message }}"
      }
    }
  ]
}


# create index template
PUT _index_template/shop-template
{
  "index_patterns": ["logs-shop-*"],
  "data_stream": {},
  "priority": 200,
  "template": {
    "settings": {
      "index.lifecycle.name": "shop-policy",
      "index.default_pipeline": "shop-pipeline"
    },
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" },
        "level":      { "type": "keyword" },
        "user":       { "type": "keyword" },
        "order_id":   { "type": "keyword" },
        "amount":     { "type": "long" },
        "status":     { "type": "keyword" }
      }
    }
  }
}



vim /etc/filebeat/filebeat.yml
-----
- type: filestream
  id: shop-logs
  paths:
    - /var/log/shop/orders.log
  index: "logs-shop-production"

  parsers:
    - ndjson:
        target: ""
        add_error_key: true
-----

### example 
{"level":"INFO" "order_id":123}


# output
{
  "message": "{\"level\":\"INFO\" \"order_id\":123}",
  "error": {
    "type": "json",
    "message": "Error decoding JSON: invalid character..."
  }
}



filebeat test config
systemctl restart filebeat


mkdir -p /var/log/shop
cat >> /var/log/shop/orders.log << 'EOF'
{"time":"2026-11-08T22:50:00","level":"INFO","user":"ali","order_id":"A1001","amount":250000,"status":"paid"}
{"time":"2026-11-08T22:51:00","level":"INFO","user":"sara","order_id":"A1002","amount":120000,"status":"paid"}
{"time":"2026-11-08T22:52:00","level":"WARN","user":"reza","order_id":"A1003","amount":500000,"status":"pending"}
{"time":"2026-11-08T22:53:00","level":"ERROR","user":"hamid","order_id":"A1004","amount":80000,"status":"failed"}
{"time":"2026-11-08T22:54:00","level":"INFO","user":"ali","order_id":"A1005","amount":300000,"status":"paid"}
{"time":"2026-11-08T22:55:00","level":"INFO","user":"mina","order_id":"A1006","amount":450000,"status":"paid"}
{"time":"2026-11-08T22:56:00","level":"ERROR","user":"sara","order_id":"A1007","amount":90000,"status":"failed"}
{"time":"2026-11-08T22:57:00","level":"INFO","user":"reza","order_id":"A1008","amount":150000,"status":"paid"}
{"time":"2026-11-08T22:58:00","level":"WARN","user":"mina","order_id":"A1009","amount":60000,"status":"pending"}
{"time":"2026-11-08T22:59:00","level":"INFO","user":"ali","order_id":"A1010","amount":200000,"status":"paid"}
{"time":"2026-11-08T23:00:00","level":"INFO","user":"broken"
EOF



GET _data_stream/logs-shop-production

```



### example - 3 
By default, Elasticsearch checks the ILM status every 10 minutes.
```sh
# change ILM check to 5 seconds
PUT _cluster/settings
{
  "transient": {
    "indices.lifecycle.poll_interval": "5s"
  }
}


PUT _ilm/policy/lab-ilm-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "1m"
          }
        }
      },
      "warm": {
        "min_age": "1m",
        "actions": {
          "migrate": {
            "enabled": false
          },
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      },
      "cold": {
        "min_age": "2m",
        "actions": {
          "migrate": {
            "enabled": false
          },
          "set_priority": {
            "priority": 0
          }
        }
      },
      "delete": {
        "min_age": "3m",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}


PUT _index_template/lab-ilm-template
{
  "index_patterns": ["lab-ilm-*"],
  "priority": 500,
  "data_stream": {},
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0,
      "index.lifecycle.name": "lab-ilm-policy"
    },
    "mappings": {
      "properties": {
        "@timestamp": {
          "type": "date"
        },
        "log.level": {
          "type": "keyword"
        },
        "service.name": {
          "type": "keyword"
        },
        "message": {
          "type": "text"
        }
      }
    }
  }
}

PUT _data_stream/lab-ilm-logs


# you can see backing index
GET _data_stream/lab-ilm-logs




POST lab-ilm-logs/_doc
{
  "@timestamp": "2026-11-13T10:00:00Z",
  "log.level": "INFO",
  "service.name": "nginx",
  "message": "Nginx started"
}

POST lab-ilm-logs/_doc
{
  "@timestamp": "2026-11-13T10:00:10Z",
  "log.level": "ERROR",
  "service.name": "nginx",
  "message": "Connection failed"
}

POST lab-ilm-logs/_doc
{
  "@timestamp": "2026-11-13T10:00:20Z",
  "log.level": "WARN",
  "service.name": "nginx",
  "message": "High response time"
}



GET lab-ilm-logs/_count


GET _data_stream/lab-ilm-logs


# reset to default
DELETE _data_stream/lab-ilm-logs

DELETE _index_template/lab-ilm-template

DELETE _ilm/policy/lab-ilm-policy


PUT _cluster/settings
{
  "transient": {
    "indices.lifecycle.poll_interval": null
  }
}


```

# Backup and restore
## s3 storage for backup
```sh
mkdir s3
cd s3
vim docker-compose.yaml
----
services:
  silo:
    image: hub.hamdocker.ir/pgsty/silo:RELEASE.2026-11-09T00-00-00Z
    container_name: silo
    restart: unless-stopped
    ports:
      - "9000:9000"  # api
      - "9001:9001"  # web-ui 
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change-me-long-password
    volumes:
      - ./data:/data
    command: server /data --console-address ":9001"
    networks:
      - silo-network

networks:
  silo-network:
    driver: bridge
    ipam:
      config:
        - subnet: 10.12.13.0/24
----------
# api works on 9000
# web-ui works on 9001


# create access and secret key
access key: GjwWKumFUSvef94QJGZK
secret key: cbb98NW3tZTI6ELodyw2r2ae8kv6o59dUd7pLy0J


# create buket
name: elastic-backups



# add below config in  /etc/elasticsearch/elasticsearch.yml in all nodes

vim /etc/elasticsearch/elasticsearch.yml
--------
s3.client.default.endpoint: "172.16.30.241:9000"
s3.client.default.protocol: http
s3.client.default.path_style_access: true
--------

systemctl restart elasticsearch.service


/usr/share/elasticsearch/bin/elasticsearch-keystore add s3.client.default.access_key
/usr/share/elasticsearch/bin/elasticsearch-keystore add s3.client.default.secret_key
/usr/share/elasticsearch/bin/elasticsearch-keystore list


# load keystore without restart 
POST _nodes/reload_secure_settings

# create repository
PUT _snapshot/silo-repo
{
  "type": "s3",
  "settings": {
    "bucket": "elastic-backups",
    "client": "default",
    "base_path": "cluster-2",
    "max_snapshot_bytes_per_sec": "40mb"
  }
}


# test repository
POST _snapshot/silo-repo/_verify

```
### example 1
```sh
PUT lab-backup-linux
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  }
}

POST lab-backup-linux/_bulk?refresh=true
{"index":{"_id":"1"}}
{"hostname":"linux-01","cpu_usage":80,"status":"warning"}
{"index":{"_id":"2"}}
{"hostname":"linux-02","cpu_usage":95,"status":"critical"}
{"index":{"_id":"3"}}
{"hostname":"linux-03","cpu_usage":20,"status":"normal"}





# create snapshot
PUT _snapshot/silo-repo/backup-01?wait_for_completion=true
{
  "indices": "lab-backup-linux",
  "include_global_state": false
}


# full backup of cluster
PUT _snapshot/silo-repo/full-backup
{
  "include_global_state": true
}


# see the status
GET _cat/snapshots/silo-repo?v 

# see the detail
GET _snapshot/silo-repo/full-backup


DELETE lab-backup-linux

GET lab-backup-linux/_search



POST _snapshot/silo-repo/full-backup/_restore?wait_for_completion=true
{
  "indices": "lab-backup-linux",
  "include_global_state": false
}


```

### example 2 - restore with another name
```sh
POST lab-backup-linux/_doc/4?refresh=true
{
  "hostname": "linux-04",
  "cpu_usage": 45,
  "status": "normal"
}


POST _snapshot/silo-repo/full-backup/_restore?wait_for_completion=true
{
  "indices": "lab-backup-linux",
  "include_global_state": false,
  "include_aliases": false,
  "rename_pattern": "(.+)",
  "rename_replacement": "restored-$1"
}



```


### example - 3 - restore ilm and index template
```sh

PUT _ingest/pipeline/lab-backup-pipeline
{
  "processors": [
    {
      "set": {
        "field": "environment",
        "value": "production"
      }
    }
  ]
}
PUT _ilm/policy/lab-backup-policy
{
  "policy": {
    "phases": {
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
PUT _index_template/lab-backup-template
{
  "index_patterns": ["lab-global-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    }
  }
}



PUT _snapshot/silo-repo/global-backup-01?wait_for_completion=true
{
  "include_global_state": true
}



DELETE _ingest/pipeline/lab-backup-pipeline
DELETE _ilm/policy/lab-backup-policy
DELETE _index_template/lab-backup-template



POST _snapshot/silo-repo/global-backup-01/_restore?wait_for_completion=true
{
  "indices": "-*",
  "include_global_state": true,
  "feature_states": ["none"]
}

```

### example - 4 - Backup & Restore Data Stream
```sh

PUT _index_template/lab-backup-ds-template
{
  "index_patterns": ["lab-backup-logs"],
  "data_stream": {},
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0
    }
  }
}


PUT _data_stream/lab-backup-logs


POST lab-backup-logs/_doc?refresh=true
{
  "@timestamp": "2026-12-24T10:00:00Z",
  "hostname": "linux-01",
  "message": "SSH login successful"
}


POST lab-backup-logs/_rollover


POST lab-backup-logs/_doc?refresh=true
{
  "@timestamp": "2026-12-24T11:00:00Z",
  "hostname": "linux-02",
  "message": "SSH login failed"
}


GET _data_stream/lab-backup-logs


PUT _snapshot/silo-repo/ds-backup-01?wait_for_completion=true
{
  "indices": "lab-backup-logs",
  "include_global_state": false
}


DELETE _data_stream/lab-backup-logs


POST _snapshot/silo-repo/ds-backup-01/_restore?wait_for_completion=true
{
  "indices": "lab-backup-logs",
  "include_global_state": false
}


GET _data_stream/lab-backup-logs  # you must see two backing index

```



### example - 4.1 - SLM(Snapshot Lifecycle Management)
[cron expresion in elasticsearch](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/api-conventions)

`Linux Cron`
```sh
<Minute> <Hour> <Day> <Month> <Weekday>

```

`Quartz Cron:`

```sh
<seconds> <minutes> <hours> <day_of_month> <month> <day_of_week> [year]

```
[simulator](https://www.freeformatter.com/cron-expression-generator-quartz.html)

[simulator](https://crontoolkit.com/)

0 0 2 * * ?      # at 2AM every day

0 0/3 * * * ?    # Every 3 minutes.

0 0/15 * * * ?   # Every 15 minutes.

```sh


PUT _slm/policy/daily-backup
{
  "schedule": "0 0/15 * * * ?",
  "name": "<daily-backup-{now/d}>",
  "repository": "silo-repo",
  "config": {
    "include_global_state": true
  },
  "retention": {
    "expire_after": "30d",
    "min_count": 5,
    "max_count": 10
  }
}

POST _slm/policy/daily-backup/_execute

GET _slm/status


POST _snapshot/silo-repo/_cleanup

----------------
# slm retention
POST _slm/_execute_retention

# execute slm retention every 5 minutes
PUT _cluster/settings
{
  "persistent": {
    "slm.retention_schedule": "0 */5 * * * ?"
  }
}
```

### example - 4.2 - Read-only Repository
```sh


# add below config in  /etc/elasticsearch/elasticsearch.yml in all nodes

vim /etc/elasticsearch/elasticsearch.yml
--------
s3.client.default.endpoint: "172.16.30.241:9000"
s3.client.default.protocol: http
s3.client.default.path_style_access: true
--------

systemctl restart elasticsearch.service


/usr/share/elasticsearch/bin/elasticsearch-keystore add s3.client.default.access_key
/usr/share/elasticsearch/bin/elasticsearch-keystore add s3.client.default.secret_key
/usr/share/elasticsearch/bin/elasticsearch-keystore list


# load keystore without restart 
POST _nodes/reload_secure_settings



PUT _snapshot/silo-repo
{
  "type": "s3",
  "settings": {
    "bucket": "elastic-backups",
    "client": "default",
    "base_path": "cluster-2",
    "readonly": true
  }
}



POST _snapshot/silo-repo/full-backup/_restore
{
  "indices": "lab-backup-linux",
  "include_global_state": false
}


```

### example - 4.3 - Disaster Recovery
```sh

# create new elasticsearch node

# Restore in new elasticsearch
chmod g+w /etc/elasticsearch
sudo -u elasticsearch /usr/share/elasticsearch/bin/elasticsearch-users useradd iman -r superuser
chmod g-w /etc/elasticsearch

curl -k -u iman https://localhost:9200/



POST _ilm/stop

POST _slm/stop

POST _watcher/_stop

POST _ml/set_upgrade_mode?enabled=true


PUT _cluster/settings
{
  "persistent": {
    "ingest.geoip.downloader.enabled": false,
    "indices.lifecycle.history_index_enabled": false,
    "xpack.monitoring.collection.enabled": false,
    "action.destructive_requires_name": false
  }
}


PUT _cluster/settings
{
  "persistent": {
    "xpack.profiling.templates.enabled": false
  }
}


# check ilm stoped
GET _ilm/status
# check slm stoped
GET _slm/status


# stop kibana
systemctl stop kibana


# delete all datastream in new node
curl -k -u iman -X DELETE "https://localhost:9200/_data_stream/*?expand_wildcards=all"


# delete all index in new node
curl -k -u iman -X DELETE "https://localhost:9200/*?expand_wildcards=all"

# check 
curl -k -u iman "https://localhost:9200/_cat/indices?v&expand_wildcards=all"


curl -k -u iman -X POST \
"https://localhost:9200/_snapshot/silo-repo/full-backup/_restore?wait_for_completion=true" \
-H "Content-Type: application/json" \
-d '{
  "indices": "*",
  "include_global_state": true
}'


curl -k -u iman "https://localhost:9200/_cat/recovery?v"


curl -k -u iman -X PUT \
"https://localhost:9200/_cluster/settings" \
-H "Content-Type: application/json" \
-d '{
  "persistent": {
    "ingest.geoip.downloader.enabled": true,
    "indices.lifecycle.history_index_enabled": true,
    "action.destructive_requires_name": true
  }
}'



curl -k -u iman -X POST "https://localhost:9200/_ilm/start"

curl -k -u iman -X POST "https://localhost:9200/_slm/start"

curl -k -u iman -X POST "https://localhost:9200/_watcher/_start"

curl -k -u iman -X POST "https://localhost:9200/_ml/set_upgrade_mode?enabled=false"

systemctl start kibana

```


## NFS 
```sh



```



# Security and RBAC
```sh

PUT shop-orders
{
  "mappings": {
    "properties": {
      "order_id": { "type": "keyword" },
      "customer": { "type": "keyword" },
      "product": { "type": "keyword" },
      "amount": { "type": "long" },
      "status": { "type": "keyword" },
      "created_at": { "type": "date" }
    }
  }
}


PUT shop-orders/_doc/1001
{
  "order_id": "1001",
  "customer": "Ali",
  "product": "Laptop",
  "amount": 85000000,
  "status": "paid",
  "created_at": "2026-11-13T10:00:00Z"
}

PUT shop-orders/_doc/1002
{
  "order_id": "1002",
  "customer": "Sara",
  "product": "Monitor",
  "amount": 15000000,
  "status": "pending",
  "created_at": "2026-11-13T10:05:00Z"
}


# 
PUT _security/role/sales-read-role
{
  "cluster": [],
  "indices": [
    {
      "names": ["shop-orders"],
      "privileges": [
        "read",
        "view_index_metadata"
      ]
    }
  ]
}

PUT _security/role/order-create-role
{
  "cluster": [],
  "indices": [
    {
      "names": ["shop-orders"],
      "privileges": ["create_doc"]
    }
  ]
}


PUT _security/role/sales-manager-role
{
  "cluster": [],
  "indices": [
    {
      "names": ["shop-orders"],
      "privileges": [
        "read",
        "write",
        "view_index_metadata"
      ]
    }
  ]
}


PUT _security/user/sales_reader
{
  "password": "SalesReader-2026!",
  "roles": ["sales-read-role"]
}

PUT _security/user/order_writer
{
  "password": "OrderWriter-2026!",
  "roles": ["order-create-role"]
}

PUT _security/user/sales_manager
{
  "password": "SalesManager-2026!",
  "roles": ["sales-manager-role"]
}




curl --cacert /etc/elasticsearch/certs/http_ca.crt \
  -u sales_reader \
  "https://localhost:9200/shop-orders/_search?pretty"


curl --cacert /etc/elasticsearch/certs/http_ca.crt \
  -u sales_reader \
  -X DELETE \
  "https://localhost:9200/shop-orders/_doc/1001"



curl --cacert /etc/elasticsearch/certs/http_ca.crt \
  -u order_writer \
  -X PUT \
  "https://localhost:9200/shop-orders/_create/1003" \
  -H "Content-Type: application/json" \
  -d '{
    "order_id": "1003",
    "customer": "Reza",
    "product": "Keyboard",
    "amount": 2500000,
    "status": "paid",
    "created_at": "2026-11-13T11:00:00Z"
  }'





# apikey
Stack Management → Security → API Keys → Create API key


curl --cacert /etc/elasticsearch/certs/http_ca.crt \
  -H "Authorization: ApiKey T1hxRzRLRUJzUkJNTlFWS2dZbkI6eWxmOGNUSENBUC1pSG5VLXpzUV9SUQ==" \
  "https://172.16.30.240:9200/training-api-monitoring/_search?pretty"




# copy encoded
POST _security/api_key
{
  "name": "api-monitoring-writer",
  "expiration": "90d",
  "role_descriptors": {
    "log-writer": {
      "cluster": [],
      "indices": [
        {
          "names": ["training-api-monitoring"],
          "privileges": ["create_doc"]
        }
      ]
    }
  }
}


PUT _security/api_key/IHql4KEBsRBMNQVKSdIY
{
  "expiration": "360d"
}

POST _security/api_key/_bulk_update
{
  "ids": [
    "API_KEY_ID_1",
    "API_KEY_ID_2"
  ],
  "expiration": "180d"
}


vim app.py
-----------
import os
from elasticsearch import Elasticsearch

es = Elasticsearch(
    [
        "https://172.16.30.240:9200",
        "https://172.16.30.242:9200",
        "https://172.16.30.243:9200"
    ],
    api_key=os.environ["ES_API_KEY"],
    ca_certs="/etc/elasticsearch/certs/http_ca.crt"
)

result = es.search(
    index="training-api-monitoring",
    size=5
)

print(result)
-------------


DELETE _security/api_key
{
  "ids": ["API_KEY_ID"]
}



```




# Reindex
```sh

# example 1 - change mapping type from string to long
PUT orders-v1
{
  "mappings": {
    "properties": {
      "customer": { "type": "keyword" },
      "amount": { "type": "keyword" },
      "status": { "type": "keyword" }
    }
  }
}

PUT orders-v1/_doc/1
{
  "customer": "Ali",
  "amount": "1500000",
  "status": "paid"
}

PUT orders-v1/_doc/2
{
  "customer": "Sara",
  "amount": "2500000",
  "status": "paid"
}

PUT orders-v1/_doc/3
{
  "customer": "Reza",
  "amount": "500000",
  "status": "pending"
}



POST _aliases
{
  "actions": [
    {
      "add": {
        "index": "orders-v1",
        "alias": "orders"
      }
    }
  ]
}




GET orders/_search



# create index with correct mapping
PUT orders-v2
{
  "mappings": {
    "properties": {
      "customer": { "type": "keyword" },
      "amount": { "type": "long" },
      "status": { "type": "keyword" }
    }
  }
}

GET orders-v2/_search

POST _reindex
{
  "source": {
    "index": "orders-v1"
  },
  "dest": {
    "index": "orders-v2"
  },
  "script": {
    "source": "ctx._source.amount = Long.parseLong(ctx._source.amount)"
  }
}

GET orders-v2/_mapping

GET orders-v2/_count

GET orders-v2/_search



GET orders-v2/_search
{
  "size": 0,
  "query": {
    "term": {
      "status": "paid"
    }
  },
  "aggs": {
    "total_amount": {
      "sum": {
        "field": "amount"
      }
    }
  }
}



POST _aliases
{
  "actions": [
    {
      "remove": {
        "index": "orders-v1",
        "alias": "orders"
      }
    },
    {
      "add": {
        "index": "orders-v2",
        "alias": "orders"
      }
    }
  ]
}

GET _alias/orders

GET orders/_search



###############################################################
## example copy only paid docs
PUT paid-orders
{
  "mappings": {
    "properties": {
      "customer": { "type": "keyword" },
      "amount": { "type": "long" },
      "status": { "type": "keyword" }
    }
  }
}


POST _reindex
{
  "source": {
    "index": "orders-v2",
    "query": {
      "term": {
        "status": "paid"
      }
    }
  },
  "dest": {
    "index": "paid-orders"
  }
}



GET paid-orders/_count


```


# Cluster MGMT in devtools
```sh

# reset elastic password
/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic -i      # give password intractively
/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic -a      # auto generate


# list all users / roles
GET _security/user
GET _security/role


# create user




# cluster health
GET _cluster/health?pretty
GET _cat/health?v

# see all nodes with ip and uuid and node name
GET _cat/nodes?v&h=id,name,ip,node.role,uptime&full_id=true

GET _cat/nodes?v&h=id,name,ip,node.role,master,heap.percent,ram.percent,cpu,load_1m,disk.used_percent,uptime&full_id=true


# get master node
GET _cat/master?v

# node info / stats
GET _nodes?pretty
GET _nodes/stats?pretty
GET _nodes/NODE_NAME/stats/jvm,os,fs





```



# import data into elastic search
![alt text](img/18.png)
```sh

# you can import csv file by (in new index)

GET training-shop-orders-csv/_count

GET training-shop-orders-csv/_mapping

GET training-shop-orders-csv/_search



# or import in existing index
PUT shop-orders-manual
{
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "order_id": { "type": "keyword" },
      "customer_id": { "type": "keyword" },
      "city": { "type": "keyword" },
      "product": { "type": "keyword" },
      "category": { "type": "keyword" },
      "quantity": { "type": "long" },
      "amount": { "type": "long" },
      "status": { "type": "keyword" },
      "payment_method": { "type": "keyword" },
      "channel": { "type": "keyword" },
      "response_time_ms": { "type": "long" }
    }
  }
}


```

# Elastic Agent and Fleet

`download integrations`

https://epr.elastic.co/search

https://epr.elastic.co/search?package=syslog_router&kibana.version=9.5.5

https://epr.elastic.co/search?package=mqtt&kibana.version=9.5.5

https://epr.elastic.co/epr/mqtt/mqtt-0.1.0.zip
https://epr.elastic.co/epr/syslog_router/syslog_router-1.0.1.zip





`agent policy`
`integration`
`output`
`elastic-agent`
``

## Install fleet server
```sh


# Generate encyption key for kibana
/usr/share/kibana/bin/kibana-encryption-keys generate

vim /etc/kibana/kibana.yml
--------
xpack.encryptedSavedObjects.encryptionKey: 1acf4d30286e8dd176a278fa0f7ab96af9c0a3c20d29ea400fae6cc004cbf3b5
xpack.reporting.encryptionKey: b2a8946c8d12380e8d2e03a63ddc8c023980959d609454e984cb043a52c538ab
xpack.security.encryptionKey: 7c4e36f9b0968473aab3b3074e874eb704dc04af370b258501b229ca2055f5c7
--------
systemctl restart kibana

```
![alt text](img/19.png)

```sh
# add fleet server
sudo ELASTIC_AGENT_FLAVOR=servers rpm -ivh elastic-agent-9.5.5-x86_64.rpm


# after installation go to kibana and add fleet server

elastic-agent enroll \
  --fleet-server-es=https://192.168.132.210:9200 \
  --fleet-server-service-token=AAEAAWVsYXN0aWMvZmxlZXQtc2VydmVyL3Rva2VuLTE3OTc0NDQyMzE5Mjk6eElYVjM4b1FRcDI4QkpmTWFCTTBRZw \
  --fleet-server-policy=fleet-server-policy \
  --fleet-server-port=8220 \
  --fleet-server-es-insecure




# fleet server api status
curl -k https://localhost:8220/api/status | jq

# debug elastic agent
sudo elastic-agent status --output full


# go to Fleet → Settings → Outputs → Edit default
# change elastic search ouput to https
# add all elastic nodes
https://172.16.30.240:9200
https://172.16.30.242:9200
https://172.16.30.243:9200

# and add in advance yaml setting
ssl.verification_mode: none


firewall-cmd --permanent --add-port=8220/tcp


systemctl restart elastic-agent
elastic-agent status


```

## add integration offline
how can we add integration in AirGapped env
```sh
vim /etc/kibana/kibana.yml
--------
xpack.fleet.isAirGapped: true
--------

systemctl restart kibana

# add system integrations
curl -k -X POST \
  -u elastic \
  -H 'Content-Type: application/zip' \
  -H 'kbn-xsrf: true' \
  http://192.168.85.190:5601/api/fleet/epm/packages \
  --data-binary @cisco_ios-1.37.0.zip


# Integrations → Installed integrations (you can see system integration )
```


## install first agent
```sh
# now create new policy named Linux-Servers
# click on this policy and add integration and select system
# Fleet → Agents → Add agent

# on server install elastic-agent
rpm -ivh elastic-agent-9.5.5-x86_64.rpm


elastic-agent enroll \
  --url=https://172.16.30.241:8220   \
  --enrollment-token=NDR4MjJxRUJIQ2dlY0Vhc0NOUWY6MlVNanROdzVpQjBQcVdNcVNCM2l5dw== \
  --insecure


elastic-agent enroll \
  --url=https://192.168.132.211:8220    \
  --enrollment-token=c1NramdLSUJadnBhdFhWVUlvTzI6eWJfSmVBbEV2U3ROMEYzTnoyZER1dw== \
  --insecure


systemctl enable --now elastic-agent
elastic-agent status

sudo elastic-agent status --output full
sudo elastic-agent inspect components --show-config

ss -tan state established # show all established connection
ss -tan | grep -i esta

ss -ntlp  # show tcp socket which is in listening state

# Observability → Infrastructure → Hosts
# Analytics → Dashboards  (search Metrics System)


# you can see your data stored in these dataview(logs-*, metrics-*)

## 
```

#### simulate established connection
```sh
vim server.py
------

import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(("127.0.0.1", 9999))
server.listen(1000)

connections = []

print("Server listening on port 9999...")

while True:
    conn, addr = server.accept()
    connections.append(conn)
    print(f"Connections: {len(connections)}")

------

vim client.py
------


import socket
import time

connections = []
COUNT = 100

for i in range(COUNT):
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        s.connect(("127.0.0.1", 9999))
        connections.append(s)
        print(f"Established: {len(connections)}")
    except Exception as e:
        print(e)
        break

print("All connections established. Press Ctrl+C to exit.")

try:
    while True:
        time.sleep(1)
except KeyboardInterrupt:
    for s in connections:
        s.close()


------


ss -nt state established


```

![alt text](img/image-1.png)

```sh
logger -t fleet-lab "Elastic Agent test message 001"
tail -f /var/log/messages

# search in kibana
message : "Elastic Agent test message 001"
```

## install elastic-agent on windows

```sh
# run in powershell
.\elastic-agent.exe install --url=https://FLEET_SERVER_IP:8220 --enrollment-token=TOKEN

Get-Service Elastic-Agent

& "C:\Program Files\Elastic\Agent\elastic-agent.exe" status


```
![alt text](img/1221.png)
```sh
host.name : "WIN-01" and event.code : "4625"


eventcreate /T INFORMATION /ID 100 /L APPLICATION /SO FleetLab /D "Elastic Agent Windows Test"
event.code : "100" and winlog.provider_name : "FleetLab"



# you can find all agent ip address using below api
GET .fleet-agents/_search
{
  "_source": [
    "local_metadata.host.hostname",
    "local_metadata.host.ip",
    "policy_id"
  ],
  "size": 100
}


```
## filestream(custom logs)
####  Lab 01 — Read custom log
```sh
# path: /var/log/myapp/*.log
# integration name: filestream custom log
# namespace: saman
# Dataset name: logsvc

# for search
data_stream.dataset : "logsvc"

sudo mkdir -p /var/log/myapp
sudo touch /var/log/myapp/app.log
vim /var/log/myapp/app.log
---------
2026-12-13 00:10:01 INFO user=admin action=login status=success
2026-12-13 00:10:02 ERROR user=ali action=login status=failed
2026-12-13 00:10:03 WARN user=reza action=upload status=timeout
----------


## now add filestream integration


echo "$(date '+%F %T') INFO user=admin action=login status=success" | sudo tee -a /var/log/myapp/app.log
echo "$(date '+%F %T') ERROR user=ali action=login status=failed" | sudo tee -a /var/log/myapp/app.log


# create ingest pipeline

PUT _ingest/pipeline/myapp-pipeline
{
  "description": "Parse custom application logs",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{TIMESTAMP_ISO8601:app.timestamp} %{LOGLEVEL:log.level} user=%{NOTSPACE:user.name} action=%{NOTSPACE:event.action} status=%{NOTSPACE:app.status}"
        ]
      }
    },
    {
      "date": {
        "field": "app.timestamp",
        "formats": ["yyyy-MM-dd HH:mm:ss"],
        "timezone": "Asia/Tehran"
      }
    },
    {
      "set": {
        "if": "ctx.app?.status == 'failed'",
        "field": "event.outcome",
        "value": "failure"
      }
    },
    {
      "set": {
        "if": "ctx.app?.status == 'success'",
        "field": "event.outcome",
        "value": "success"
      }
    }
  ]
}

# test pipeline

POST _ingest/pipeline/myapp-pipeline/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "2026-12-13 00:10:02 ERROR user=ali action=login status=failed"
      }
    },
    {
      "_source": {
        "message": "2026-12-13 00:10:03 INFO user=admin action=login status=success"
      }
    }
  ]
}


GET logs-logsvc-saman/_count

data_stream.dataset : "logsvc"


echo "$(date '+%F %T') INFO user=admin action=login status=success" | sudo tee -a /var/log/myapp/app.log
echo "$(date '+%F %T') ERROR user=ali action=login status=failed" | sudo tee -a /var/log/myapp/app.log



```


####  Lab 02 — Read custom log
```sh
# create new policy and join your host to this policy

# Integration name: python filestream
# Namespace: test12
# Dataset name: pythonapp
#  Path: /var/log/pythonapp/*.log

# filter in discover
data_stream.dataset : "pythonapp"

mkdir -p /opt/myapp
mkdir -p /var/log/pythonapp/
vim  /opt/myapp/app.py
---------
import logging
import random
import time

logging.basicConfig(
    filename="/var/log/pythonapp/application.log",
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s"
)

while True:
    event = random.choice([
        "success", "warning", "error"
    ])

    if event == "success":
        logging.info("Request completed successfully")

    elif event == "warning":
        logging.warning("Request processing is slow")

    else:
        logging.error("Database connection failed")

    time.sleep(2)

---------

python3 /opt/myapp/app.py

# now assgin filestream integration to this policy

data_stream.dataset : "pythonapp"


```
![alt text](img/20.png)

```sh

# search in discover 
# data_stream.dataset: "pythonapp"
# data_stream.dataset : "pythonapp" and message: "error"
```
![alt text](img/21.png)

```sh
# now create ingest pipeline
PUT _ingest/pipeline/pythonapp-pipeline
{
  "description": "Parse MyApp application logs",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{TIMESTAMP_ISO8601:log_time} \\| %{LOGLEVEL:log.level} \\| %{GREEDYDATA:message}"
        ]
      }
    },
    {
      "date": {
        "field": "log_time",
        "formats": ["yyyy-MM-dd HH:mm:ss,SSS"],
        "timezone": "Asia/Tehran"
      }
    },
    {
      "remove": {
        "field": "log_time"
      }
    }
  ]
}



# then in policy and filestream integration add your ingest pipeline
```
![alt text](img/22.png)

```sh
# you can search 
# data_stream.dataset: "pythonapp" and log.level: "ERROR"
# data_stream.dataset: "pythonapp"



```
####  Lab 03 — json log input
```sh

# Integration name: json filestream
# Namespace: test13
# Dataset name: jsonapp
#  Path: /var/log/logjson/*.log

# filter in discover
data_stream.dataset : "jsonapp"


mkdir -p /var/log/logjson
sudo tee -a /var/log/logjson/app.log <<'EOF'
{"timestamp":"2026-12-13T20:10:00Z","level":"ERROR","user":"admin","action":"login","status":"failed","source_ip":"192.168.10.20"}
{"timestamp":"2026-12-13T20:11:00Z","level":"INFO","user":"ali","action":"logout","status":"success","source_ip":"192.168.10.30"}
{"timestamp":"2026-12-13T20:12:00Z","level":"WARN","user":"reza","action":"upload","status":"timeout","source_ip":"192.168.10.40"}
EOF



PUT _ingest/pipeline/myapp-json-pipeline
{
  "processors": [
    {
      "json": {
        "field": "message",
        "target_field": "app"
      }
    },
    {
      "date": {
        "field": "app.timestamp",
        "formats": ["ISO8601"]
      }
    },
    {
      "rename": {
        "field": "app.user",
        "target_field": "user.name",
        "ignore_missing": true
      }
    },
    {
      "rename": {
        "field": "app.source_ip",
        "target_field": "source.ip",
        "ignore_missing": true
      }
    },
    {
      "rename": {
        "field": "app.action",
        "target_field": "event.action",
        "ignore_missing": true
      }
    },
    {
      "set": {
        "if": "ctx.app?.status == 'failed'",
        "field": "event.outcome",
        "value": "failure"
      }
    },
    {
      "set": {
        "if": "ctx.app?.status == 'success'",
        "field": "event.outcome",
        "value": "success"
      }
    }
  ]
}

```

####  Lab 04 — Pipeline Failure Handling
```sh

# Integration name: custom log filestream
# Namespace: test14
# Dataset name: customlog
#  Path: /var/log/customlog/*.log

vim /var/log/customlog/app.log
-----------
2026-12-13 10:00:00 INFO user=admin action=login status=success
2026-12-13 10:00:01 ERROR user=ali action=login status=failed
THIS IS AN INVALID LOG
------------



PUT _ingest/pipeline/myapp-resilient
{
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{TIMESTAMP_ISO8601:app.timestamp} %{LOGLEVEL:log.level} user=%{NOTSPACE:user.name} action=%{NOTSPACE:event.action} status=%{NOTSPACE:app.status}"
        ],
        "on_failure": [
          {
            "set": {
              "field": "error.message",
              "value": "{{ _ingest.on_failure_message }}"
            }
          },
          {
            "set": {
              "field": "event.kind",
              "value": "pipeline_error"
            }
          },
          {
            "set": {
              "field": "event.category",
              "value": "configuration"
            }
          }
        ]
      }
    },
    {
      "set": {
        "if": "ctx.app?.status == 'failed'",
        "field": "event.outcome",
        "value": "failure"
      }
    }
  ]
}




POST _ingest/pipeline/myapp-resilient/_simulate
{
  "docs": [
    {
      "_source": {
        "message": "2026-12-13 10:00:00 INFO user=admin action=login status=success"
      }
    },
    {
      "_source": {
        "message": "2026-12-13 10:00:01 ERROR user=ali action=login status=failed"
      }
    },
    {
      "_source": {
        "message": "THIS IS AN INVALID LOG"
      }
    }
  ]
}



data_stream.dataset : "customlog"

event.kind : "pipeline_error"
error.message : *

```






####  Lab 05 — Read log from fortigate device
```sh
# add fortinet_fortigate integration using
curl -k -X POST   -u elastic:elastic   -H 'Content-Type: application/zip'   -H 'kbn-xsrf: true'   http://192.168.132.210:5601/api/fleet/epm/packages   --data-binary @fortinet_fortigate-1.37.2.zip


# create another policy called `syslog collector`

# now add integration
# Integration name: fortinet_fortigate log collector
# Timezone: Asia/Tehran
# Namespace: fortilog

data_stream.dataset : "customlog"
```
![alt text](img/forti.png)

```sh

vim fortigate_simulator.py
-------
#!/usr/bin/env python3
"""FortiGate-style Syslog simulator for UDP and TCP (RFC 6587 octet-counting).

This generates synthetic, documentation-only events. It is not a FortiGate
emulator and its fields/log IDs should be validated against the target
FortiOS version and Elastic integration package.
"""

import argparse
import random
import signal
import socket
import sys
import time
from datetime import datetime, timezone, timedelta

TZ = timezone(timedelta(hours=3, minutes=30))
RUNNING = True


def stop(_signum, _frame):
    global RUNNING
    RUNNING = False


def fortigate_clock():
    now = datetime.now(TZ)
    return now.strftime("%Y-%m-%d"), now.strftime("%H:%M:%S"), int(time.time() * 1_000_000_000)


def common_prefix(logid, log_type, subtype, level="notice"):
    date, clock, eventtime = fortigate_clock()
    return (
        f'<190>date={date} time={clock} devname="FGT-LAB-01" '
        f'devid="FGVM000000000001" eventtime={eventtime} tz="+0330" '
        f'logid="{logid}" type="{log_type}" subtype="{subtype}" '
        f'level="{level}" vd="root"'
    )


def traffic_log():
    src = random.choice(["192.168.10.20", "192.168.10.30", "192.168.20.15", "192.168.20.25"])
    dst = random.choice(["203.0.113.10", "198.51.100.20", "8.8.8.8"])
    proto, service, port = random.choice([(6, "HTTPS", 443), (6, "HTTP", 80), (17, "DNS", 53), (6, "SSH", 22)])
    action = random.choices(["accept", "deny"], weights=[75, 25])[0]
    srcport = random.randint(20000, 60000)
    transport = random.randint(20000, 60000)
    return (
        common_prefix("0000000013", "traffic", "forward") +
        f' srcip={src} srcport={srcport} srcintf="LAN" srcintfrole="lan"'
        f' dstip={dst} dstport={port} dstintf="WAN1" dstintfrole="wan"'
        f' srccountry="Reserved" dstcountry="Reserved" sessionid={random.randint(100000, 999999)}'
        f' proto={proto} action="{action}" policyid=10 policytype="policy"'
        f' service="{service}" trandisp="snat" transip=203.0.113.5 transport={transport}'
        f' duration={random.randint(1, 300)} sentbyte={random.randint(1000, 100000)}'
        f' rcvdbyte={random.randint(1000, 500000)} sentpkt={random.randint(1, 100)}'
        f' rcvdpkt={random.randint(1, 150)}'
    )


def utm_log():
    return (
        common_prefix("1059028704", "utm", "app-ctrl", "warning") +
        f' eventtype="app-ctrl-all" srcip=192.168.10.30 dstip=198.51.100.20'
        f' srcport=51432 dstport=443 srcintf="LAN" srcintfrole="lan"'
        f' dstintf="WAN1" dstintfrole="wan" proto=6 service="HTTPS"'
        f' appid=40568 app="HTTPS.BROWSER" appcat="Web.Client" action="block"'
        f' policyid=15 sessionid={random.randint(100000, 999999)} apprisk="medium"'
        f' msg="Application blocked by policy"'
    )


def system_event_log():
    return (
        common_prefix("0100032001", "event", "system") +
        ' logdesc="System configuration changed" user="admin"'
        ' ui="https(192.168.10.50)" action="Edit"'
        ' cfgpath="firewall.policy" cfgobj="10" msg="Policy updated"'
    )


def vpn_log():
    return (
        common_prefix("0101039944", "event", "vpn") +
        ' logdesc="IPsec phase 1 status changed" action="tunnel-up"'
        ' remip=198.51.100.50 locip=203.0.113.5 vpntunnel="SITE-A-VPN" role="responder"'
    )


def auth_log():
    return (
        common_prefix("0100032001", "event", "system", "warning") +
        ' logdesc="Admin login failed" user="admin"'
        ' ui="https(192.168.10.99)" action="login" status="failed"'
        ' reason="invalid_password"'
    )


EVENTS = [
    ("TRAFFIC", traffic_log, 65),
    ("UTM", utm_log, 15),
    ("SYSTEM", system_event_log, 8),
    ("VPN", vpn_log, 7),
    ("AUTH", auth_log, 5),
]


def make_socket(protocol, host, port, timeout):
    if protocol == "udp":
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.settimeout(timeout)
        return sock

    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(timeout)
    sock.connect((host, port))
    return sock


def send_event(sock, protocol, message):
    payload = message.encode("utf-8")
    if protocol == "udp":
        sock.sendto(payload, DESTINATION)
    else:
        # RFC 6587 octet-counting: <MSG-LEN><SP><SYSLOG-MSG>
        frame = str(len(payload)).encode("ascii") + b" " + payload
        sock.sendall(frame)


def main():
    global DESTINATION
    parser = argparse.ArgumentParser(description="Generate FortiGate-style Syslog over UDP or TCP.")
    parser.add_argument("--host", default="127.0.0.1", help="Syslog collector IP/hostname")
    parser.add_argument("--port", type=int, default=9514, help="Syslog collector port")
    parser.add_argument("--protocol", choices=["udp", "tcp"], default="udp")
    parser.add_argument("--interval", type=float, default=1.0, help="Seconds between events")
    parser.add_argument("--timeout", type=float, default=5.0, help="TCP connect/send timeout")
    parser.add_argument("--count", type=int, default=0, help="Stop after N events; 0 means unlimited")
    parser.add_argument("--seed", type=int, default=None, help="Optional random seed for repeatable event selection")
    args = parser.parse_args()

    if args.port < 1 or args.port > 65535:
        parser.error("--port must be between 1 and 65535")
    if args.interval < 0:
        parser.error("--interval cannot be negative")
    if args.count < 0:
        parser.error("--count cannot be negative")
    if args.seed is not None:
        random.seed(args.seed)

    DESTINATION = (args.host, args.port)
    signal.signal(signal.SIGINT, stop)
    signal.signal(signal.SIGTERM, stop)

    sock = None
    sent = 0
    print(f"FortiGate-style Syslog simulator: {args.protocol.upper()}")
    print(f"Destination: {args.host}:{args.port}")
    if args.protocol == "tcp":
        print("Framing: RFC 6587 octet-counting")

    try:
        if args.protocol == "udp":
            sock = make_socket("udp", args.host, args.port, args.timeout)

        while RUNNING and (args.count == 0 or sent < args.count):
            event_name, generator, _weight = random.choices(EVENTS, weights=[e[2] for e in EVENTS])[0]
            message = generator()

            if args.protocol == "tcp":
                if sock is None:
                    try:
                        sock = make_socket("tcp", args.host, args.port, args.timeout)
                        print("[INFO] TCP connection established")
                    except OSError as exc:
                        print(f"[WARN] TCP connect failed: {exc}; retrying in 3s", file=sys.stderr)
                        time.sleep(3)
                        continue

            try:
                send_event(sock, args.protocol, message)
                sent += 1
                print(f"[{sent:06d}] [{event_name}] {message}", flush=True)
            except OSError as exc:
                print(f"[WARN] Send failed: {exc}", file=sys.stderr)
                if args.protocol == "tcp" and sock is not None:
                    try:
                        sock.close()
                    except OSError:
                        pass
                    sock = None
                time.sleep(1)
                continue

            if args.interval:
                time.sleep(args.interval)

    finally:
        if sock is not None:
            sock.close()
        print(f"Stopped. Events sent: {sent}")


if __name__ == "__main__":
    main()

-------

python3 fortigate_simulator.py --host 192.168.10.50 --port 9514 --protocol tcp

# search in discover
tags: "fortinet-fortigate" 

```

## Fleet server HA
```sh

# show the fleet server and output for specific agent
sudo elastic-agent inspect | less
ss -atn state established | grep 8220


sudo ELASTIC_AGENT_FLAVOR=servers rpm -ivh elastic-agent-9.5.5-x86_64.rpm


elastic-agent enroll \
  --fleet-server-es=https://192.168.132.210:9200 \
  --fleet-server-service-token=AAEAAWVsYXN0aWMvZmxlZXQtc2VydmVyL3Rva2VuLTE3OTc1Mjc3Mzg1ODQ6djlibmFmc25RdzI5d3dyVTk5MHFVUQ \
  --fleet-server-policy=fleet-server-policy \
  --fleet-server-port=8220 \
  --fleet-server-es-insecure


```


## Docker integrations in elastic agent
```sh
add docker integration to policy 

```
![alt text](img/30.png)


![alt text](img/31.png)


## Nginx integration
```sh

vim /etc/nginx/conf.d/monitoring.conf
-------
server {
    listen 127.0.0.1:8081;

    location /nginx_status {
        stub_status;
        access_log off;

        allow 127.0.0.1;
        deny all;
    }
}

-------

nginx -t
systemctl reload nginx

curl http://127.0.0.1:8081/nginx_status

# Fleet → Agent policies → Nginx-Servers → Add integration → Nginx

```

![alt text](img/32.png)

```sh
# generate fake traffik
for i in {1..100}; do
    curl -s http://localhost/ > /dev/null
    curl -s http://localhost/notfound > /dev/null
done

```

![alt text](img/33.png)



## promethues exporter and elastic-agent
```sh
python -m venv venv
source venv/bin/activate

pip3 install prometheus-client


vim chrony_exporter.py
------
import subprocess
import time

from prometheus_client import start_http_server, REGISTRY
from prometheus_client.core import GaugeMetricFamily, CounterMetricFamily


class ChronyCollector:

    def collect(self):

        output = subprocess.check_output(
            ["chronyc", "-n", "ntpdata"],
            text=True,
            timeout=10
        )

        gauge_fields = {
            "Stratum": "stratum",
            "Offset": "offset_seconds",
            "Root delay": "root_delay_seconds",
            "Root dispersion": "root_dispersion_seconds",
            "Peer delay": "peer_delay_seconds",
            "Peer dispersion": "peer_dispersion_seconds",
            "Response time": "response_time_seconds",
            "Jitter asymmetry": "jitter_asymmetry",
            "Poll interval": "poll_interval",
            "Precision": "precision",
            "Leap status": "leap_status",
            "Authenticated": "authenticated"
        }

        counter_fields = {
            "Total TX": "tx",
            "Total RX": "rx",
            "Total valid RX": "valid_rx",
            "Total good RX": "good_rx",
            "Total kernel TX": "kernel_tx",
            "Total kernel RX": "kernel_rx",
            "Total HW TX": "hw_tx",
            "Total HW RX": "hw_rx"
        }

        gauges = {
            key: GaugeMetricFamily(
                f"chrony_{name}",
                f"Chrony {key}",
                labels=["ntp_server"]
            )
            for key, name in gauge_fields.items()
        }

        counters = {
            key: CounterMetricFamily(
                f"chrony_{name}",
                f"Chrony {key}",
                labels=["ntp_server"]
            )
            for key, name in counter_fields.items()
        }

        leap_status = {
            "Normal": 0,
            "Insert second": 1,
            "Delete second": 2,
            "Not synchronised": 3
        }

        server = None

        for line in output.splitlines():

            if ":" not in line:
                continue

            key, value = line.split(":", 1)
            key = key.strip()
            value = value.strip()

            if key == "Remote address":
                server = value.split()[0]
                continue

            if server is None:
                continue

            try:
                if key == "Leap status":
                    gauges[key].add_metric(
                        [server],
                        leap_status.get(value, -1)
                    )

                elif key == "Authenticated":
                    gauges[key].add_metric(
                        [server],
                        int(value == "Yes")
                    )

                elif key in gauges:
                    gauges[key].add_metric(
                        [server],
                        float(value.split()[0])
                    )

                elif key in counters:
                    counters[key].add_metric(
                        [server],
                        float(value.split()[0])
                    )

            except (ValueError, IndexError):
                continue

        yield from gauges.values()
        yield from counters.values()


REGISTRY.register(ChronyCollector())

start_http_server(9105, addr="127.0.0.1")

print("Chrony Exporter started on port 9105")

while True:
    time.sleep(60)
-----

python chrony_exporter.py

curl 127.0.0.1:9105


# now add prometheus integration to a policy
# Integration name: chrony-monitoring
# namespace: chrony
# Hosts: 127.0.0.1:9105
# Metrics Path: /metrics
# Period: 60s
# Metrics Filters Include: chrony_*
# Rate Counters: disabled
# Use Types: enabled



```







# alerting

## Alerting example - 1 
![alt text](img/2.png)

```sh

Kibana Alerting + Index Connector + n8n 

# on kibana server create encryption key
/usr/share/kibana/bin/kibana-encryption-keys generate
vim /etc/kibana/kibana.yml
----
xpack.encryptedSavedObjects.encryptionKey: "YOUR_GENERATED_KEY"
----
systemctl restart kibana




vim payment-monitor.sh
--------
#!/bin/bash

LOG_FILE="/tmp/payment.log"

SERVICES=("payment-api" "auth-api" "order-api")

while true
do
    TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
    SERVICE=${SERVICES[$RANDOM % ${#SERVICES[@]}]}

    RANDOM_NUMBER=$((RANDOM % 10))

    if [ "$RANDOM_NUMBER" -lt 6 ]; then
        LEVEL="INFO"
        MESSAGE="Request processed successfully"

    elif [ "$RANDOM_NUMBER" -lt 8 ]; then
        LEVEL="WARNING"
        MESSAGE="Response time is higher than expected"

    else
        LEVEL="ERROR"
        MESSAGE="Database connection refused"
    fi

    echo "$TIMESTAMP [$LEVEL] service=$SERVICE message=\"$MESSAGE\"" \
        >> "$LOG_FILE"

    sleep 5
done
-------

chmod +x payment-monitor.sh
./payment-monitor.sh

tail -f /tmp/payment.log

# create ingest pipeline

PUT _ingest/pipeline/payment-log-pipeline
{
  "description": "Parse raw Bash application logs",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "%{TIMESTAMP_ISO8601:log_timestamp} \\[%{LOGLEVEL:log.level}\\] service=%{NOTSPACE:service.name} message=\"%{GREEDYDATA:event.original_message}\""
        ]
      }
    },
    {
      "date": {
        "field": "log_timestamp",
        "formats": ["ISO8601"],
        "target_field": "@timestamp"
      }
    },
    {
      "set": {
        "field": "event.dataset",
        "value": "payment.monitoring"
      }
    },
    {
      "remove": {
        "field": "log_timestamp"
      }
    }
  ]
}


# now read this log using elastic agent (filestream integration)
# path: /tmp/payment.log
# integration name: filestream custom log for alert
# namespace: custom_alert
# Dataset name: alertsvc

# for search
data_stream.dataset : "alertsvc"


# now test in discover
data_stream.dataset : "alertsvc"  and log.level : "ERROR" AND service.name : "payment-api"

```
create rule for detecting problem

![alt text](img/alert20.png)
choose elasticsearch query
![alt text](img/alert21.png)
![alt text](img/alert22.png)



```sh




# create index for storing alerts
PUT custom-alerts
{
  "mappings": {
    "properties": {
      "rule_id": {
        "type": "keyword"
      },
      "rule_name": {
        "type": "keyword"
      },
      "alert_id": {
        "type": "keyword"
      },
      "alert_uuid": {
        "type": "keyword"
      },
      "alert_status": {
        "type": "keyword"
      },
      "notification_status": {
        "type": "keyword"
      },
      "message": {
        "type": "text"
      },
      "created_at": {
        "type": "date"
      },
      "sent_at": {
        "type": "date"
      },
      "retry_count": {
        "type": "integer"
      }
    }
  }
}



# now create index connector
# Stack Management → Connectors
```

![alt text](img/alert23.png)
![alt text](img/alert24.png)

```sh

# connector_name: Elastic Notification Service
# connector_id: Elastic Notification Service
# Write to index: custom-alerts


# now go to rule and update active and recovery actions
# define Active Action
{
  "rule_id": "{{rule.id}}",
  "rule_name": "{{rule.name}}",
  "alert_id": "{{alert.id}}",
  "alert_uuid": "{{alert.uuid}}",
  "alert_status": "active",
  "notification_status": "pending",
  "message": "{{context.message}}",
  "created_at": "{{date}}",
  "retry_count": 0
}

```
![alt text](img/26.png)


```sh
# define Recovery Action
{
  "rule_id": "{{rule.id}}",
  "rule_name": "{{rule.name}}",
  "alert_id": "{{alert.id}}",
  "alert_uuid": "{{alert.uuid}}",
  "alert_status": "resolved",
  "notification_status": "pending",
  "message": "Alert recovered: {{rule.name}}",
  "created_at": "{{date}}",
  "retry_count": 0
}
```




## Advance Alerting
```sh
PUT custom-alerts
{
  "mappings": {
    "properties": {
      "rule_id":             { "type": "keyword" },
      "rule_name":           { "type": "keyword" },
      "alert_id":            { "type": "keyword" },
      "alert_uuid":          { "type": "keyword" },
      "alert_status":        { "type": "keyword" },
      "severity":            { "type": "keyword" },
      "category":            { "type": "keyword" },
      "resource":            { "type": "keyword" },
      "message":             { "type": "text" },
      "tags":                { "type": "keyword" },
      "notification_status": { "type": "keyword" },
      "created_at":          { "type": "date" },
      "sent_at":             { "type": "date" },
      "retry_count":         { "type": "integer" },
      "last_error":          { "type": "text" },
      "next_retry_at":       { "type": "date" }
    }
  }
}


Stack Management → Connectors → Create connector
# Connector name: Elastic Notification Service
# Index : custom-alerts
# Execution time field: created_at
# Refresh index: Disabled



# action template
## Active Action Template
{
  "rule_id": "{{rule.id}}",
  "rule_name": "{{rule.name}}",
  "alert_id": "{{alert.id}}",
  "alert_uuid": "{{alert.uuid}}",
  "alert_status": "active",
  "severity": "high",
  "category": "infrastructure",
  "resource": "{{alert.id}}",
  "message": "{{context.message}}",
  "tags": ["linux", "cpu"],
  "notification_status": "pending",
  "retry_count": 0
}
```
![alt text](img/alert99.png)

```sh
## Recovery Action Template

{
  "rule_id": "{{rule.id}}",
  "rule_name": "{{rule.name}}",
  "alert_id": "{{alert.id}}",
  "alert_uuid": "{{alert.uuid}}",
  "alert_status": "resolved",
  "severity": "high",
  "category": "infrastructure",
  "resource": "{{alert.id}}",
  "message": "Problem recovered: {{rule.name}}",
  "tags": ["linux", "cpu"],
  "notification_status": "pending",
  "retry_count": 0
}
## n8n 
```
![alt text](img/alert100.png)
```sh

## create apikey for alert user

POST /_security/api_key
{
  "name": "n8n-notification-service",
  "role_descriptors": {
    "notification_role": {
      "cluster": [],
      "indices": [
        {
          "names": ["custom-alerts"],
          "privileges": ["read", "index"]
        }
      ]
    }
  }
}

## go to stack management and api key and see the apikey generated


# n8n
## step 1 - go to Credentials(create header auth credentail)
# name: Authorization
# value: ApiKey YOUR_ENCODED_KEY

```

![alt text](img/alert101.png)

```sh
## step 2 - create workflow called "Elastic Notification Service"
## add below nodes
# create Schedule Trigger (every 30s)
```
![alt text](img/alert102.png)

```sh

## add http request node (called "Get Pending Alerts")
# Method: POST
# URL: https://192.168.132.210:9200/custom-alerts/_search
# Authentication: Generic Credential Type
# Generic Auth Type: Header Auth
# Send Body: Enabled
# Body Content Type: JSON
# this is the body
{
  "size": 100,
  "seq_no_primary_term": true,
  "query": {
    "term": {
      "notification_status": "pending"
    }
  },
  "sort": [
    {
      "created_at": "asc"
    }
  ]
}
# Ignore SSL Issues (Insecure)

```

![alt text](img/alert103.png)
![alt text](img/alert104.png)

```sh
## step 3  (add Split Out node)
# Node
# Field to Split Out: hits.hits
# Include : No Other Fields

```

![alt text](img/alert105.png)

```sh
# step 4 - add another node for Claim Notification(add http requst node)
# Name: Claim Notification
# Method: POST
# URL : https://192.168.132.210:9200/custom-alerts/_update/{{ $json._id }}?if_seq_no={{ $json._seq_no }}&if_primary_term={{ $json._primary_term }}
# Authentication: Generic Credential Type
# Generic Auth Type: Header Auth
# Credential: Notification
# Send Body: Enabled
# Body Content Type: JSON
{
  "doc": {
    "notification_status": "processing"
  }
}

```

![alt text](img/alert106.png)

![alt text](img/alert107.png)

![alt text](img/alert108.png)

```sh
# see the Claim Notification output

```
![alt text](img/alert109.png)
```sh
# Step 5 - create format message
## add Edit Fields (Set)
# Node Name: Format Message
# Mode: Manual Mapping
# notification_message
```
![alt text](img/alert110.png)

```sh
{{ $('Split Out').item.json._source.alert_status === 'active' ? '🔴 PROBLEM' : '🟢 RECOVERED' }}

Rule: {{ $('Split Out').item.json._source.rule_name }}
Severity: {{ $('Split Out').item.json._source.severity }}
Category: {{ $('Split Out').item.json._source.category }}
Resource: {{ $('Split Out').item.json._source.resource }}
Message: {{ $('Split Out').item.json._source.message }}
Time: {{ $('Split Out').item.json._source.created_at }}



## step 6 - create a bot in bale and in n8n create creditail for bale

```
![alt text](img/alert111.png)

```sh
# now add telegram node in n8n
# Node Name: Send Notification
# Resource: Message
# Operation: Send Message
# Chat ID: <chat-id>
# Text: {{ $json.notification_message }}

https://tapi.bale.ai/bot<token>/getUpdates
```
![alt text](img/alert112.png)
![alt text](img/alert113.png)
![alt text](img/alert115.png)

```sh
# step 7 - add http request node for Mark as Sent
# Node Name: Mark as Sent
# Method: POST
# Authentication: Header Auth
# Send Body: Enabled
# Body Content Type: JSON
# URL: https://192.168.132.210:9200/custom-alerts/_update/{{ $('Split Out').item.json._id }}


{
  "doc": {
    "notification_status": "sent",
    "sent_at": "{{ $now.toUTC().toISO() }}"
  }
}


```
![alt text](img/alert114.png)

```sh
# step 8 - add http request node for Mark as Failed

# Node Name: Mark as Failed
# Method: POST
# Authentication: Header Auth
# Send Body: Enabled
# Body Content Type: JSON
# URL: https://192.168.132.210:9200/custom-alerts/_update/{{ $('Split Out').item.json._id }}

# body
{
  "doc": {
    "notification_status": "failed"
  }
}

```

### Example-1 - cpu usage
```sh
# kql: data_stream.dataset : "system.cpu"
 
# add below field to table
## @timestamp
## host.name
## system.cpu.total.norm.pct
```
![alt text](img/graph1.png)

```sh

# create rule
Stack Management → Rules → Create rule
create rule type "Metric threshold"




# Name:	High CPU Usage
# Aggregation:	Average
# Metric:	system.cpu.total.norm.pct
# Condition:	Is above
# Threshold:	0.8
# Time window:	5 minutes
# Check every:	1 minute
# Group by:	host.name
------------

# WHEN	Average
# OF Select a field	system.cpu.total.norm.pct
# IS ABOVE	80
# FOR THE LAST	5 minutes
# Filter	data_stream.dataset : "system.cpu"
# Group alerts by	host.name
# If there is no data: Do nothing



## Active Action Template
{
  "rule_id": "{{rule.id}}",
  "rule_name": "{{rule.name}}",
  "alert_id": "{{alert.id}}",
  "alert_uuid": "{{alert.uuid}}",
  "alert_status": "active",
  "severity": "high",
  "category": "infrastructure",
  "resource": "{{context.group}}",
  "message": "High CPU usage on {{context.group}}. Current value: {{context.value}}, Threshold: {{context.threshold}}",
  "tags": ["linux", "cpu"],
  "notification_status": "pending",
  "retry_count": 0
}

## Recovery Action Template
{
  "rule_id": "{{rule.id}}",
  "rule_name": "{{rule.name}}",
  "alert_id": "{{alert.id}}",
  "alert_uuid": "{{alert.uuid}}",
  "alert_status": "resolved",
  "severity": "high",
  "category": "infrastructure",
  "resource": "{{context.group}}",
  "message": "CPU utilization on {{context.group}} has returned to normal. Current value: {{context.value}}",
  "tags": ["linux", "cpu"],
  "notification_status": "pending",
  "retry_count": 0
}



dnf install stress-ng -y
stress-ng --cpu 0 --cpu-load 95 --timeout 7m


```



## ElasticAlert

### Setup Elasticalert
```sh
podman pull hub.hamdocker.ir/jertel/elastalert2:2

mkdir elasticalerts
cd elasticalerts
vim docker-compose.yaml
---------
services:
  elastalert:
    image: hub.hamdocker.ir/jertel/elastalert2:2
    container_name: elastalert
    restart: unless-stopped
    volumes:
      - ./config.yaml:/opt/elastalert/config.yaml:ro,Z
      - ./rules:/opt/elastalert/rules:ro,Z
    command: ["--verbose"]
---------


vim config.yaml
------------
rules_folder: /opt/elastalert/rules

run_every:
  seconds: 10

buffer_time:
  minutes: 15

es_host: 192.168.132.213
es_port: 9200

es_hosts:
  - "192.168.132.213:9200"
  - "192.168.132.214:9200"

use_ssl: true
verify_certs: false

es_username: elastic
es_password: "YOUR_PASSWORD"

writeback_index: elastalert_status

alert_time_limit:
  days: 2
--------------

mkdir rules

tree .
.
├── config.yaml
├── docker-compose.yaml
└── rules


podman compose up -d
podman logs -f elastalert

GET _cat/indices/elastalert*?v

```
### Example 1 - 
Whenever a log with the `ERROR` level is ingested into Elasticsearch, ElastAlert should detect it and display an alert in the container logs.
```sh

PUT lab-alerts
{
  "mappings": {
    "properties": {
      "@timestamp": {
        "type": "date"
      },
      "log.level": {
        "type": "keyword"
      },
      "message": {
        "type": "text"
      },
      "host.name": {
        "type": "keyword"
      }
    }
  }
}


vim rules/error-log.yaml
--------
name: Error Log Detection
type: any
index: lab-alerts
timestamp_field: "@timestamp"
filter:
  - term:
      log.level: "ERROR"
realert:
  minutes: 0
alert:
  - debug
--------
podman compose restart


PUT _ingest/pipeline/lab-alert-pipeline
{
  "processors": [
    {
      "set": {
        "field": "@timestamp",
        "value": "{{{_ingest.timestamp}}}"
      }
    }
  ]
}



POST lab-alerts/_doc?pipeline=lab-alert-pipeline
{
  "log.level": "INFO",
  "host.name": "linux-server01",
  "message": "SSH service started"
}

```







# Clustering - 1
## add node to cluster
![img](img/3.png)
### node 1 - 132.210
```sh
setenforce 0


GET /

GET _cat/nodes?v

GET _cluster/health?pretty

cat /etc/elasticsearch/elasticsearch.yml | egrep -v "^#"


vim /etc/elasticsearch/elasticsearch.yml
-----
# comment below line
# discovery.type: single-node
# cluster.initial_master_nodes: ["node1"]

cluster.name: my-elastic-cluster
node.name: node1

# add below line
discovery.seed_hosts:
  - "192.168.132.210:9300"
  - "192.168.132.211:9300"
  - "192.168.132.212:9300"

http.host: 0.0.0.0
transport.host: 192.168.132.210
-----

sudo chown root:elasticsearch /etc/elasticsearch/service_tokens
sudo chmod 640 /etc/elasticsearch/service_tokens
sudo systemctl restart elasticsearch

curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://192.168.132.210:9200/_cat/nodes?v
# you have to see only one node

# generate enrollment token 
sudo /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s node

# this is the outpub
eyJ2ZXIiOiI4LjE0LjAiLCJhZHIiOlsiMTcyLjE2LjMwLjI0MDo5MjAwIl0sImZnciI6IjZiOTc1ZTMyMjg0NWYzNzFhZmE0Zjk5ZWQ3ZDBjNTFhYjIxMGUzNmY0ZjE1YjIyMWMyYmE2NDk1ZGE5NjQ0M2EiLCJrZXkiOiJfYVlMaWFFQjZrd01zMjVheUNpZzo0NnpWQzlMX0IxLUY1bHcwUzhEa193In0=


```

### node 2 - 132.211

```sh

setenforce 0
# disable or config firewalld

rpm -i elasticsearch-9.5.5-x86_64.rpm

sudo /usr/share/elasticsearch/bin/elasticsearch-reconfigure-node --enrollment-token "eyJ2ZXIiOiI4LjE0LjAiLCJhZHIiOlsiMTkyLjE2OC4xMzIuMjEwOjkyMDAiXSwiZmdyIjoiNDhkOGQzZDAzZmFjN2UyMjNkY2FlMGMwOWVjZmQ0MjNiNjg1ZWI4YTRkYTc5Yjc2Zjg3ZTVmMmMyYThmMmQzMSIsImtleSI6IkpFdUFzYUlCdTVGRDB1R3A0MlZzOldONGx3TDQ0c2pxSVBSUVRERVN0OUEifQ=="



vim /etc/elasticsearch/elasticsearch.yml
----
cluster.name: my-elastic-cluster
node.name: node2
network.host: 192.168.132.211
http.host: 0.0.0.0

discovery.seed_hosts:
  - "192.168.132.210:9300"
  - "192.168.132.211:9300"
  - "192.168.132.212:9300"

# comment below line
#discovery.seed_hosts: ["127.0.0.1:9300"]
# cluster.initial_master_nodes: ["node1"]

---

systemctl enable --now elasticsearch.service
systemctl restart elasticsearch.service



# on node one run call below api to see how many node you have in your cluster
curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://192.168.132.210:9200/_cat/nodes?v



```
### node 3 - 132.212

```sh

setenforce 0
# disable or config firewalld


rpm -i elasticsearch-9.5.5-x86_64.rpm

sudo /usr/share/elasticsearch/bin/elasticsearch-reconfigure-node --enrollment-token "eyJ2ZXIiOiI4LjE0LjAiLCJhZHIiOlsiMTkyLjE2OC4xMzIuMjEwOjkyMDAiXSwiZmdyIjoiNDhkOGQzZDAzZmFjN2UyMjNkY2FlMGMwOWVjZmQ0MjNiNjg1ZWI4YTRkYTc5Yjc2Zjg3ZTVmMmMyYThmMmQzMSIsImtleSI6IktvR3ZzYUlCYm9mT1ItMkc5T2Z0Ok1wRFhwZkhSSnpXWnhzUEhiTlVoMVEifQ==" --verbose



vim /etc/elasticsearch/elasticsearch.yml
----

cluster.name: my-elastic-cluster
node.name: node3

network.host: 192.168.132.212
http.host: 0.0.0.0

discovery.seed_hosts:
  - "192.168.132.210:9300"
  - "192.168.132.211:9300"
  - "192.168.132.212:9300"

# comment below line
# discovery.seed_hosts: ["127.0.0.1:9300"]
# cluster.initial_master_nodes: ["node1"]

---

systemctl enable --now elasticsearch.service



# on node one run call below api to see how many node you have in your cluster
curl --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic https://172.16.30.240:9200/_cat/nodes?v

```





## Node Roles
```sh
vim /etc/elasticsearch/elasticsearch.yml
----
node.roles: [master]
node.roles: [data]
node.roles: [master, data, data_hot, data_warm]

----

```

## reconfigure kibana
```sh

vim /etc/kibana/kibana.yml
------
elasticsearch.hosts: ["https://192.168.132.210:9200", "https://192.168.132.211:9200", "https://192.168.132.212:9200"]
------



# add monitoring for cluster
GET _cat/nodes?v
GET _cluster/health

# on all server
metricbeat modules disable elasticsearch
metricbeat modules enable elasticsearch-xpack


# /usr/share/elasticsearch/bin/elasticsearch-reset-password -u remote_monitoring_user -i

vim /etc/metricbeat/metricbeat.yml
--------
setup.kibana:

  # Kibana Host
  # Scheme and port can be left out and will be set to the default (http and 5601)
  # In case you specify and additional path, the scheme is required: http://localhost:5601/path
  # IPv6 addresses should always be defined as: https://[2001:db8::1]:5601
  # host: "localhost:5601"
  host: "https://192.168.132.210:5601"
  username: "elastic"
  password: "elastic"
  ssl.verification_mode: none


output.elasticsearch:
  hosts:
    - "192.168.132.210:9200"
    - "192.168.132.211:9200"
    - "192.168.132.212:9200"
  protocol: "https"
  loadbalance: true
  username: "elastic"
  password: "elastic"
  ssl.verification_mode: none
-----------

vim /etc/metricbeat/modules.d/elasticsearch-xpack.yml
-------
- module: elasticsearch
  #metricsets:
  #  - ccr
  #  - cluster_stats
  #  - enrich
  #  - index
  #  - index_recovery
  #  - index_summary
  #  - ingest_pipeline
  #  - ml_job
  #  - node
  #  - node_stats
  #  - pending_tasks
  #  - security_stats
  #  - shard
  xpack.enabled: true
  period: 10s
  hosts: ["https://localhost:9200"]
  ssl.verification_mode: none
  username: "elastic"
  password: "elastic"
  #api_key: "foo:bar"
  #scope: node
-------

systemctl restart metricbeat.service


```
### add data nodes
##### add data01 - 132.213
```sh

rpm -i elasticsearch-9.5.5-x86_64.rpm

sudo /usr/share/elasticsearch/bin/elasticsearch-reconfigure-node --enrollment-token "eyJ2ZXIiOiI4LjE0LjAiLCJhZHIiOlsiMTkyLjE2OC4xMzIuMjEwOjkyMDAiXSwiZmdyIjoiNDhkOGQzZDAzZmFjN2UyMjNkY2FlMGMwOWVjZmQ0MjNiNjg1ZWI4YTRkYTc5Yjc2Zjg3ZTVmMmMyYThmMmQzMSIsImtleSI6ImozcUNzcUlCSkM0M3FOX2Q2aFJJOlFGVEdZQ0hfS1VuU2pqM0lqQ2l2cUEifQ==" --verbose


vim /etc/elasticsearch/elasticsearch.yml
--------
cluster.name: my-elastic-cluster
node.name: node3

network.host: 192.168.132.213
http.host: 0.0.0.0

discovery.seed_hosts:
  - "192.168.132.210:9300"
  - "192.168.132.211:9300"
  - "192.168.132.212:9300"

# comment below line
# discovery.seed_hosts: ["127.0.0.1:9300"]
# cluster.initial_master_nodes: ["node1"]

node.roles:
  - data
  - ingest
  - ml
  - transform
  - remote_cluster_client

-------------
systemctl enable --now elasticsearch

```

##### add data01 - 132.214
```sh

rpm -i elasticsearch-9.5.5-x86_64.rpm

sudo /usr/share/elasticsearch/bin/elasticsearch-reconfigure-node --enrollment-token "eyJ2ZXIiOiI4LjE0LjAiLCJhZHIiOlsiMTkyLjE2OC4xMzIuMjEwOjkyMDAiXSwiZmdyIjoiNDhkOGQzZDAzZmFjN2UyMjNkY2FlMGMwOWVjZmQ0MjNiNjg1ZWI4YTRkYTc5Yjc2Zjg3ZTVmMmMyYThmMmQzMSIsImtleSI6ImozcUNzcUlCSkM0M3FOX2Q2aFJJOlFGVEdZQ0hfS1VuU2pqM0lqQ2l2cUEifQ==" --verbose


vim /etc/elasticsearch/elasticsearch.yml
--------
cluster.name: my-elastic-cluster
node.name: data02

network.host: 192.168.132.213
http.host: 0.0.0.0

discovery.seed_hosts:
  - "192.168.132.210:9300"
  - "192.168.132.211:9300"
  - "192.168.132.212:9300"

# comment below line
# discovery.seed_hosts: ["127.0.0.1:9300"]
# cluster.initial_master_nodes: ["node1"]

node.roles:
  - data
  - ingest
  - ml
  - transform
  - remote_cluster_client

-------------
systemctl enable --now elasticsearch

GET _cat/shards/lab-promotion?v

GET _cat/allocation?v
GET _cluster/health

GET _cat/shards?v&s=node



```



### Shard allocation and cluster mgmt
```sh

GET _cat/allocation?v
GET _nodes/stats/fs

# add new node and delete old node
# step 1 - add new data node

# step 2 - move all shards(primary + replica) from old data ndoe
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._name": "data01"
  }
}


# step 3. ensure all shard moved successfully
GET _cat/allocation?v
GET _cluster/health


# step 4. stop and remove all old node
systemctl disable --now elasticsearch
rpm -e elasticsearch

rm -rf /etc/elasticsearch
rm -rf /var/lib/elasticsearch
rm -rf /var/log/elasticsearch


# step 5. change setting to default
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.exclude._name": null
  }
}





## shard allocation per node
GET _cat/allocation?v
GET _cat/shards?v&h=index,shard,prirep,state,store,node&s=node
```










# Query DSL, KQL,  ES|QL
```sh

PUT training-api-monitoring
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "service.name": { "type": "keyword" },
      "host.name": { "type": "keyword" },
      "log.level": { "type": "keyword" },
      "message": { "type": "text" },
      "http.request.method": { "type": "keyword" },
      "http.response.status_code": { "type": "integer" },
      "url.path": { "type": "keyword" },
      "client.ip": { "type": "ip" },
      "user.name": { "type": "keyword" },
      "duration_ms": { "type": "long" },
      "event.outcome": { "type": "keyword" },
      "service.environment": { "type": "keyword" }
    }
  }
}



mkdir python
cd python
python3 -m venv venv

source venv/bin/activate

pip install elasticsearch

vim generate-api-logs.py
----
import random
from datetime import datetime, timedelta, timezone
from getpass import getpass
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk

ES_HOSTS = [
    "https://172.16.30.240:9200",
    "https://172.16.30.242:9200",
    "https://172.16.30.243:9200"
]

INDEX = "training-api-monitoring"
TOTAL_DOCUMENTS = 10000

password = getpass("Elasticsearch Password: ")

es = Elasticsearch(
    ES_HOSTS,
    basic_auth=("elastic", password),
    ca_certs="/etc/elasticsearch/certs/http_ca.crt"
)

SERVICES = {
    "payment-service": ("/api/payment", "POST"),
    "auth-service": ("/api/login", "POST"),
    "order-service": ("/api/orders", "POST"),
    "product-service": ("/api/products", "GET"),
    "user-service": ("/api/users", "GET")
}

HOSTS = [
    "app-server-01",
    "app-server-02",
    "app-server-03"
]

USERS = [
    "ali", "reza", "sara", "mina",
    "hamid", "maryam", "admin"
]

STATUS_CODES = [200, 201, 400, 401, 403, 404, 500, 503]
WEIGHTS = [55, 15, 5, 5, 3, 5, 8, 4]

MESSAGES = {
    200: "Request completed successfully",
    201: "Resource created successfully",
    400: "Invalid request parameters",
    401: "Authentication failed",
    403: "Access denied",
    404: "Resource not found",
    500: "Database connection failed",
    503: "Service temporarily unavailable"
}

def generate_documents():

    now = datetime.now(timezone.utc)

    for i in range(TOTAL_DOCUMENTS):

        service = random.choice(list(SERVICES))
        path, method = SERVICES[service]

        status = random.choices(
            STATUS_CODES,
            weights=WEIGHTS,
            k=1
        )[0]

        if status >= 500:
            level = "ERROR"
            duration = random.randint(1000, 5000)

        elif status >= 400:
            level = "WARN"
            duration = random.randint(100, 1500)

        else:
            level = "INFO"
            duration = random.randint(20, 800)

        timestamp = now - timedelta(
            seconds=random.randint(0, 7 * 24 * 60 * 60)
        )

        yield {
            "_index": INDEX,
            "_source": {
                "@timestamp": timestamp.isoformat(),
                "service": {
                    "name": service,
                    "environment": random.choice(
                        ["production", "production", "test"]
                    )
                },
                "host": {
                    "name": random.choice(HOSTS)
                },
                "log": {
                    "level": level
                },
                "message": MESSAGES[status],
                "http": {
                    "request": {
                        "method": method
                    },
                    "response": {
                        "status_code": status
                    }
                },
                "url": {
                    "path": path
                },
                "client": {
                    "ip": f"192.168.10.{random.randint(10, 30)}"
                },
                "user": {
                    "name": random.choice(USERS)
                },
                "duration_ms": duration,
                "event": {
                    "outcome": (
                        "failure" if status >= 400
                        else "success"
                    )
                }
            }
        }

success, errors = bulk(
    es,
    generate_documents(),
    chunk_size=500,
    refresh=True
)

print(f"Inserted documents: {success}")

----



GET training-api-monitoring/_count
GET training-api-monitoring/_mapping

# create dataview called  API Monitoring Lab




```

## Query DSL
```sh
# go to dev-tools and run 


# list all docs
GET training-api-monitoring/_search
{
  "query": {
    "match_all": {}
  }
}

# limit only 10 document
GET training-api-monitoring/_search
{
  "size": 10,
  "query": {
    "match_all": {}
  }
}


# exact search
# term (find exect value fo a specific feild)
GET training-api-monitoring/_search
{
  "query": {
    "term": {
      "log.level": "ERROR"
    }
  }
}


# you can limit
# 
GET training-api-monitoring/_search
{  
  "size": 2,
  "query": {
    "term": {
      "log.level": "ERROR"
    }
  }
}

# log.level: ERROR or WARN
GET training-api-monitoring/_search
{
  "query": {
    "terms": {
      "log.level": ["ERROR", "WARN"]
    }
  }
}





# find a pattern in a feild using match
# match 
GET training-api-monitoring/_search
{
  "query": {
    "match": {
      "message": "database connection"
    }
  }
}



GET training-api-monitoring/_search
{
  "query": {
    "range": {
      "duration_ms": {
        "gt": 1000
      }
    }
  }
}



GET training-api-monitoring/_search
{
  "query": {
    "range": {
      "duration_ms": {
        "gte": 500,
        "lte": 2000
      }
    }
  }
}



GET training-api-monitoring/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "term": {
            "service.name": "payment-service"
          }
        },
        {
          "term": {
            "log.level": "ERROR"
          }
        }
      ]
    }
  }
}








GET training-api-monitoring/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "service.environment": "production"
          }
        },
        {
          "range": {
            "duration_ms": {
              "gt": 1000
            }
          }
        }
      ]
    }
  }
}


# at least one rule must pass
GET training-api-monitoring/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "term": {
            "service.name": "payment-service"
          }
        },
        {
          "term": {
            "service.name": "auth-service"
          }
        }
      ],
      "minimum_should_match": 1
    }
  }
}


GET training-api-monitoring/_search
{
  "query": {
    "bool": {
      "must_not": [
        {
          "term": {
            "log.level": "INFO"
          }
        }
      ]
    }
  }
}
################

GET training-api-monitoring/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "service.environment": "production"
          }
        },
        {
          "range": {
            "duration_ms": {
              "gt": 1000
            }
          }
        }
      ],
      "should": [
        {
          "term": {
            "service.name": "payment-service"
          }
        },
        {
          "term": {
            "service.name": "order-service"
          }
        }
      ],
      "minimum_should_match": 1,
      "must_not": [
        {
          "term": {
            "log.level": "INFO"
          }
        }
      ]
    }
  }
}




# select only some feild

GET training-api-monitoring/_search
{
  "_source": [
    "service.name",
    "log.level",
    "duration_ms"
  ],
  "size": 10
}


# find error in last 24 hours
GET training-api-monitoring/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "log.level": "ERROR"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "now-24h",
              "lte": "now"
            }
          }
        }
      ]
    }
  }
}



```

## KQL (Kibana Query Language)
```sh

# go to discover and in search field 

field_name: value
# example
log.level: "ERROR"
service.name: "payment-service"
http.response.status_code: 500
http.response.status_code: 401
http.response.status_code: 403

client.ip: "192.168.10.15"

# AND OR
service.name: "payment-service" AND log.level: "ERROR"
log.level: "ERROR" OR log.level: "WARN"
log.level: (ERROR OR WARN)
# show all log.level except INFO
NOT log.level: "INFO"


service.environment: "production" AND (log.level: "ERROR" OR log.level: "WARN")
duration_ms > 1000
http.response.status_code >= 500


message: database
message: "Database connection"

database

host.name: app-server*
url.path: /api/*
service.name: payment*


# show docs which have client.ip feild
# نمایش داکیومنت هایی که فیلد زیر را دارند
client.ip: *

NOT client.ip: *


# نمایش لاگهایی که در 30ساعت گذشته است
@timestamp >= now-30h

# نمایش خطاهایی که در ۲۴ ساعت گذشته است
log.level: "ERROR" AND @timestamp >= now-24h




service.name: "payment-service" AND
service.environment: "production" AND
http.response.status_code >= 500 AND
duration_ms > 1000

```

## ES|QL (Elasticsearch Query Language)
```sh
# in kibana discover change query type to ESQL
FROM training-api-monitoring | LIMIT 10



FROM training-api-monitoring | WHERE http.response.status_code >= 500 | LIMIT 100



FROM training-api-monitoring | WHERE service.name == "payment-service" AND log.level == "ERROR" | LIMIT 100

FROM training-api-monitoring | WHERE log.level IN ("ERROR", "WARN") | LIMIT 100



FROM training-api-monitoring | KEEP @timestamp, service.name, log.level, message | LIMIT 100

FROM training-api-monitoring | SORT duration_ms DESC | KEEP service.name, url.path, duration_ms | LIMIT 10

FROM training-api-monitoring | SORT duration_ms ASC | KEEP service.name, url.path, duration_ms | LIMIT 10


FROM training-api-monitoring | STATS total_requests = COUNT(*)

FROM training-api-monitoring | STATS avg_duration = AVG(duration_ms)

FROM training-api-monitoring |  WHERE http.response.status_code <= 300 | STATS avg_duration = AVG(duration_ms)

FROM training-api-monitoring | STATS total_requests = COUNT(*) BY service.name | SORT total_requests DESC


FROM training-api-monitoring
| STATS
    total_requests = COUNT(*),
    avg_duration = AVG(duration_ms),
    max_duration = MAX(duration_ms),
    min_duration = MIN(duration_ms)
  BY service.name
| SORT avg_duration DESC




FROM training-api-monitoring
| EVAL duration_seconds = duration_ms / 1000.0
| KEEP service.name, duration_ms, duration_seconds
| LIMIT 10



FROM training-api-monitoring
| STATS
    total = COUNT(*),
    errors = COUNT(*) WHERE http.response.status_code >= 500
  BY service.name
| EVAL error_rate = ROUND(errors * 100.0 / total, 2)
| SORT error_rate DESC
| KEEP service.name, error_rate, errors, total


```



# Elastic Defend
```sh


elastic-agent status --output full
whoami
id
uname -a
ls -la /tmp

```





# n8n integration

```sh
docker volume create n8n_data
docker pull  hub.hamdocker.ir/n8nio/n8n:2.32.5
docker run -d \
 --name n8n \
 -p 5678:5678 \
 -e GENERIC_TIMEZONE="Asia/Tehran" \
 -e TZ="Asia/Tehran" \
 -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true \
 -e N8N_SECURE_COOKIE=false \
 -v n8n_data:/home/node/.n8n \
 hub.hamdocker.ir/n8nio/n8n:2.32.5

```


# send you data or log into elasticsearch directly using python
```sh
vim app.py
-----

import requests
import random
import time
import urllib3
from datetime import datetime, timezone

# Disable SSL warnings (Self-Signed)
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

ELASTIC_URL = "https://192.168.1.100:9200"
USERNAME = "elastic"
PASSWORD = "YourPassword"

INDEX_NAME = "linux-login-logs"

users = ["admin", "root", "iman", "test", "developer"]

servers = [
    "linux-web-01",
    "linux-db-01",
    "linux-app-01"
]

ips = [
    "192.168.1.10",
    "192.168.1.20",
    "10.10.10.15",
    "172.16.1.50"
]

while True:

    log = {
        "@timestamp": datetime.now(timezone.utc).isoformat(),
        "username": random.choice(users),
        "source_ip": random.choice(ips),
        "server": random.choice(servers),
        "event_type": "user_login",
        "status": random.choice(["success", "success", "failed"])
    }

    try:
        response = requests.post(
            f"{ELASTIC_URL}/{INDEX_NAME}/_doc",
            json=log,
            auth=(USERNAME, PASSWORD),
            verify=False,
            timeout=10
        )

        response.raise_for_status()

        print("Sent successfully:", log)

    except requests.exceptions.RequestException as e:
        print("Elasticsearch Error:", e)

    time.sleep(3)

-----


# see 10 last docs
GET linux-login-logs/_search
{
  "size": 10,
  "sort": [
    {
      "@timestamp": "desc"
    }
  ]
}

```


# kibana spaces

![alt text](img/34.png)
![alt text](img/35.png)
![alt text](img/36.png)
![alt text](img/37.png)
![alt text](img/38.png)
![alt text](img/39.png)




```sh



PUT _security/user/devops_user
{
  "password": "asdfadsf",
  "roles": ["devops-viewer"],
  "full_name": "DevOps User",
  "enabled": true
}

```

## chnage between spaces
![alt text](img/39.png)




# kibana dashboarding

```sh
# import visitor-interests
```
![alt text](img/42.png)
![alt text](img/43.png)



## renew cluster certificate
```sh

# http ca and certificate
# you can see the expire date for http 
sudo /usr/share/elasticsearch/bin/elasticsearch-keystore show xpack.security.http.ssl.keystore.secure_password

# see the expire date for http certificate
openssl s_client -connect 172.16.30.240:9200 -servername localhost </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# see the expire date for http ca certificate
openssl x509 -in http_ca.crt -noout -dates -subject -issuer





# transport certificate
# you can see the expire date for transport 
sudo /usr/share/elasticsearch/bin/elasticsearch-keystore show xpack.security.transport.ssl.keystore.secure_password


# transport certificate expiry date
openssl pkcs12 -in transport.p12 -clcerts -nokeys | openssl x509 -noout -subject -issuer -dates


# transport CA certificate expiry date
openssl pkcs12 -in transport.p12 -cacerts -nokeys | openssl x509 -noout -subject -issuer -dates









# renew certificate for http

## backup

# Create backup directory
mkdir -p /root/elasticsearch-backup

# Backup Elasticsearch configuration
cp -a /etc/elasticsearch/elasticsearch.yml /root/elasticsearch-backup/

# Backup Elasticsearch Keystore
cp -a /etc/elasticsearch/elasticsearch.keystore /root/elasticsearch-backup/

# backup Certificroot/elasticsearch-certs-backupate
mkdir /root/elasticsearch-certs-backup
cp -a /etc/elasticsearch/certs /root/elasticsearch-certs-backup



mkdir -p /root/elastic-renew
cd /root/elastic-renew

# 18250 --> 50 year
# 2920 ----> 8 year
/usr/share/elasticsearch/bin/elasticsearch-certutil ca --pem --days 2920  # when ask the output name enter: http-ca-new.zip

cp /usr/share/elasticsearch/http-ca-new.zip .

unzip http-ca-new.zip

ca/
├── ca.crt
└── ca.key

openssl x509 -in ca/ca.crt -noout -subject -issuer -dates

# create certificate for http nodes
/usr/share/elasticsearch/bin/elasticsearch-certutil http
# answer
Generate CSR?                           n
Use an existing CA?                     y
CA certificate                          /root/elastic-renew/ca/ca.crt
CA private key                          /root/elastic-renew/ca/ca.key
Certificate validity                    7y
Generate one certificate per node?      y


# give the password: asdfASDflkjhasdf
# give the output file name: 
cp /usr/share/elasticsearch/elasticsearch-ssl-http.zip .

unzip elasticsearch-ssl-http.zip -d output

tree  output/

cd output/elasticsearch
openssl pkcs12 -in  http.p12 -clcerts -nokeys | openssl x509 -noout -subject -issuer -dates

# replace new certificate in elastic 

cp /root/elastic-renew/ca/ca.crt /etc/elasticsearch/certs/http_ca_new.crt
cp /root/elastic-renew/output/elasticsearch/http.p12 /etc/elasticsearch/certs/http_new.p12

cd /etc/elasticsearch/certs
ls -lah 

-rw-rw----. 1 root elasticsearch 1.9K Oct 28 08:45 http_ca.crt
-rw-r--r--. 1 root root          1.2K Nov 23 22:27 http_ca_new.crt
-rw-r--r--. 1 root root          3.6K Nov 23 22:27 http_new.p12
-rw-rw----. 1 root elasticsearch 9.9K Oct 28 08:45 http.p12
-rw-rw----. 1 root elasticsearch 5.8K Oct 28 08:45 transport.p12




chown  root:elasticsearch /etc/elasticsearch/certs/http_ca_new.crt
chown  root:elasticsearch /etc/elasticsearch/certs/http_new.p12

chmod 640 /etc/elasticsearch/certs/http_new.p12 /etc/elasticsearch/certs/http_ca_new.crt

ls -lah 
-rw-rw----. 1 root elasticsearch  1935 Oct 28 08:45 http_ca.crt
-rw-r-----. 1 root elasticsearch  1224 Nov 23 22:27 http_ca_new.crt
-rw-r-----. 1 root elasticsearch  3668 Nov 23 22:27 http_new.p12
-rw-rw----. 1 root elasticsearch 10077 Oct 28 08:45 http.p12
-rw-rw----. 1 root elasticsearch  5838 Oct 28 08:45 transport.p12



vim  /etc/elasticsearch/elasticsearch.yml
--------
xpack.security.http.ssl:
  enabled: true
  keystore.path: certs/http_new.p12
--------


/usr/share/elasticsearch/bin/elasticsearch-keystore add xpack.security.http.ssl.keystore.secure_password

# restart the nodes
systemctl restart elasticsearch

openssl s_client -connect 172.16.30.240:9200 -servername localhost </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates



```






