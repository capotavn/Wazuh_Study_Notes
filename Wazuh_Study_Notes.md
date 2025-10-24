# HƯỚNG DẪN TOÀN DIỆN VỀ WAZUH - TỪ CƠ BẢN ĐẾN NÂNG CAO

## Mục lục
- [PHẦN 1: TỔNG QUAN VỀ WAZUH](#phần-1-tổng-quan-về-wazuh)
- [PHẦN 2: KIẾN TRÚC CỦA WAZUH](#phần-2-kiến-trúc-của-wazuh)
- [PHẦN 3: CÀI ĐẶT WAZUH](#phần-3-cài-đặt-wazuh)
- [PHẦN 4: CẤU HÌNH VÀ QUẢN LÝ AGENTS](#phần-4-cấu-hình-và-quản-lý-agents)
- [PHẦN 5: DECODERS VÀ RULES](#phần-5-decoders-và-rules)
- [PHẦN 6: CÁC TÍNH NĂNG NÂNG CAO](#phần-6-các-tính-năng-nâng-cao)
- [PHẦN 7: TÍCH HỢP VÀ MỞ RỘNG](#phần-7-tích-hợp-và-mở-rộng)
- [PHẦN 8: MONITORING VÀ ALERTING](#phần-8-monitoring-và-alerting)
- [PHẦN 9: BEST PRACTICES VÀ TỐI ƯU](#phần-9-best-practices-và-tối-ưu)
- [PHẦN 10: TROUBLESHOOTING](#phần-10-troubleshooting)

---

## PHẦN 1: TỔNG QUAN VỀ WAZUH

### 1.1 Wazuh là gì?

Wazuh là nền tảng bảo mật mã nguồn mở và miễn phí, cung cấp các tính năng **XDR (Extended Detection and Response)** và **SIEM (Security Information and Event Management)** thống nhất cho việc bảo vệ endpoints và cloud workloads. Wazuh có khả năng bảo vệ các môi trường on-premises, ảo hóa, container và cloud-based.

### 1.2 Các tính năng chính

Wazuh cung cấp các khả năng sau:
- **Log data analysis** - Phân tích dữ liệu log
- **File Integrity Monitoring (FIM)** - Giám sát tính toàn vẹn file
- **Vulnerability Detection** - Phát hiện lỗ hổng bảo mật  
- **Security Configuration Assessment (SCA)** - Đánh giá cấu hình bảo mật
- **Malware Detection** - Phát hiện mã độc
- **Incident Response** - Phản ứng sự cố
- **Regulatory Compliance** - Tuân thủ quy định (PCI DSS, GDPR, HIPAA, etc.)

### 1.3 Ai đang sử dụng Wazuh?

Wazuh được sử dụng rộng rãi bởi:
- Các công ty xử lý thanh toán và tổ chức tài chính (PCI DSS compliance)
- CERN (Tổ chức Nghiên cứu Hạt nhân Châu Âu)
- Bộ Quốc phòng Tây Ban Nha
- Alfamart
- Wind Telecom
- Nhiều tổ chức giáo dục và chính phủ

---

## PHẦN 2: KIẾN TRÚC CỦA WAZUH

### 2.1 Các thành phần chính

Giải pháp Wazuh bao gồm **Wazuh agent** (triển khai trên các endpoints được giám sát) và ba thành phần trung tâm:

#### A. Wazuh Server (Manager)
- Phân tích dữ liệu nhận được từ agents
- Xử lý thông qua các decoder và rule
- Sử dụng threat intelligence để tìm kiếm IOCs
- Một server đơn có thể phân tích dữ liệu từ hàng trăm hoặc hàng nghìn agents
- Có thể mở rộng theo chiều ngang khi cấu hình như một cluster

**Các thành phần của Wazuh Server:**
- **Agent enrollment service**: Đăng ký agents mới
- **Agent connection service**: Quản lý kết nối với agents  
- **Analysis engine**: Xử lý dữ liệu bằng decoders và rules
- **Wazuh API**: Giao diện lập trình
- **Cluster daemon**: Cho phép mở rộng theo chiều ngang
- **Filebeat**: Chuyển tiếp alerts đến Wazuh indexer

#### B. Wazuh Indexer
- Công cụ tìm kiếm và phân tích full-text có khả năng mở rộng cao
- Lập chỉ mục và lưu trữ các cảnh báo được tạo bởi Wazuh server
- Cung cấp khả năng tìm kiếm và phân tích dữ liệu gần thời gian thực
- Có thể cấu hình single-node hoặc multi-node cluster
- Dựa trên OpenSearch (fork của Elasticsearch)

#### C. Wazuh Dashboard
- Giao diện web để visualize và phân tích dữ liệu
- Dashboard sẵn có cho:
  - Threat hunting
  - Regulatory compliance (PCI DSS, GDPR, CIS, HIPAA, NIST 800-53)
  - File integrity monitoring
  - Vulnerability detection
  - Configuration assessment
  - Cloud infrastructure monitoring

#### D. Wazuh Agent
Kiến trúc modular với các modules:
- **Log collector**: Đọc flat log files và Windows events
- **File integrity monitoring**: Giám sát thay đổi trong hệ thống file
- **Security Configuration Assessment (SCA)**: Đánh giá cấu hình liên tục
- **System inventory**: Quét định kỳ để thu thập dữ liệu inventory
- **Malware detection**: Phát hiện anomalies và rootkits
- **Active Response**: Tự động phản ứng khi phát hiện mối đe dọa

### 2.2 Luồng dữ liệu và cổng kết nối

**Cổng mặc định:**
- **1514/tcp**: Agent connection service (agent ↔ server)
- **1515/tcp**: Agent enrollment service
- **1516/tcp**: Wazuh cluster daemon
- **9200/tcp**: Wazuh indexer API
- **443/tcp**: Wazuh dashboard web interface
- **55000/tcp**: Wazuh API

---

## PHẦN 3: CÀI ĐẶT WAZUH

### 3.1 Yêu cầu phần cứng

**Đối với triển khai Quickstart (all-in-one):**

| Số Agents | CPU | RAM | Storage (90 ngày) |
|-----------|-----|-----|-------------------|
| 1-25      | 4 vCPU | 8 GiB | 50 GB |
| 25-50     | 8 vCPU | 8 GiB | 100 GB |
| 50-100    | 8 vCPU | 8 GiB | 200 GB |

**Đối với môi trường lớn hơn:** Nên triển khai distributed deployment với multi-node cluster.

### 3.2 Hệ điều hành hỗ trợ

**Wazuh Central Components (64-bit):**
- Amazon Linux 2, Amazon Linux 2023
- CentOS 7, 8
- Red Hat Enterprise Linux 7, 8, 9
- Ubuntu 16.04, 18.04, 20.04, 22.04, 24.04

**Wazuh Agent hỗ trợ:**
- Linux (hầu hết các distros)
- Windows (XP trở lên)
- macOS
- Solaris, AIX, HP-UX

### 3.3 Cài đặt nhanh (All-in-One)

```bash
# Tải và chạy Wazuh installation assistant
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a

# Sau khi cài đặt xong, thông tin đăng nhập sẽ hiển thị:
# User: admin
# Password: <ADMIN_PASSWORD>
# URL: https://<WAZUH_DASHBOARD_IP_ADDRESS>

# Xem lại passwords cho tất cả users
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt

# Disable repository sau khi cài đặt để tránh upgrade ngoài ý muốn
# Cho RHEL/CentOS:
sed -i "s/^enabled=1/enabled=0/" /etc/yum.repos.d/wazuh.repo
# Cho Ubuntu/Debian:
sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
apt update
```

### 3.4 Cài đặt từng bước (Step-by-Step)

#### Bước 1: Tạo certificates

```bash
# Tải tools và config
curl -sO https://packages.wazuh.com/4.13/wazuh-certs-tool.sh
curl -sO https://packages.wazuh.com/4.13/config.yml

# Chỉnh sửa config.yml với IP addresses của các nodes
nano config.yml
```

**Ví dụ config.yml:**
```yaml
nodes:
  # Wazuh indexer nodes
  indexer:
    - name: node-1
      ip: "10.0.0.1"
    - name: node-2
      ip: "10.0.0.2"
    - name: node-3
      ip: "10.0.0.3"

  # Wazuh server nodes
  server:
    - name: wazuh-1
      ip: "10.0.0.4"
      node_type: master
    - name: wazuh-2
      ip: "10.0.0.5"
      node_type: worker

  # Wazuh dashboard nodes
  dashboard:
    - name: dashboard
      ip: "10.0.0.6"
```

```bash
# Tạo certificates
./wazuh-certs-tool.sh

# Nén các files cần thiết
tar -cvf ./wazuh-certificates.tar -C ./wazuh-certificates/ .

# Copy file tar này đến tất cả các nodes
scp wazuh-certificates.tar user@node-ip:/tmp/
```

#### Bước 2: Cài đặt Wazuh Indexer

```bash
# Cài đặt package (Ubuntu/Debian)
apt-get update
apt-get install wazuh-indexer

# Extract certificates
tar -xvf /tmp/wazuh-certificates.tar -C /etc/wazuh-indexer/certs/

# Cấu hình /etc/wazuh-indexer/opensearch.yml
# Thay đổi network.host và cluster.initial_master_nodes

# Khởi động service
systemctl daemon-reload
systemctl enable wazuh-indexer
systemctl start wazuh-indexer

# Chạy security init script (chỉ một lần trên một node)
/usr/share/wazuh-indexer/bin/indexer-security-init.sh
```

#### Bước 3: Cài đặt Wazuh Server

```bash
# Cài đặt package
apt-get install wazuh-manager

# Khởi động service
systemctl daemon-reload
systemctl enable wazuh-manager
systemctl start wazuh-manager

# Cài đặt Filebeat
apt-get install filebeat

# Cấu hình Filebeat để gửi logs đến Wazuh indexer
# Edit /etc/filebeat/filebeat.yml

# Khởi động Filebeat
systemctl daemon-reload
systemctl enable filebeat
systemctl start filebeat
```

#### Bước 4: Cài đặt Wazuh Dashboard

```bash
# Cài đặt package
apt-get install wazuh-dashboard

# Extract certificates
tar -xvf /tmp/wazuh-certificates.tar -C /etc/wazuh-dashboard/certs/

# Cấu hình /etc/wazuh-dashboard/opensearch_dashboards.yml
# Set server.host và opensearch.hosts

# Khởi động service
systemctl daemon-reload
systemctl enable wazuh-dashboard
systemctl start wazuh-dashboard
```

---

## PHẦN 4: CẤU HÌNH VÀ QUẢN LÝ AGENTS

### 4.1 Cài đặt Wazuh Agent

**Trên Linux:**
```bash
# Ubuntu/Debian
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.x.x-1_amd64.deb
sudo dpkg -i wazuh-agent_4.x.x-1_amd64.deb

# RHEL/CentOS
yum install wazuh-agent

# Cấu hình agent
/var/ossec/bin/agent-auth -m MANAGER_IP

# Khởi động agent
systemctl start wazuh-agent
systemctl enable wazuh-agent
```

**Trên Windows:**
```powershell
# Download installer từ Wazuh website
# Hoặc sử dụng PowerShell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.x.x-1.msi -OutFile wazuh-agent.msi

# Cài đặt với Manager IP
msiexec.exe /i wazuh-agent.msi /q WAZUH_MANAGER="10.0.0.4" WAZUH_REGISTRATION_SERVER="10.0.0.4"

# Khởi động service
NET START WazuhSvc
```

### 4.2 Cấu hình Agent

**File cấu hình chính:**
- Linux: `/var/ossec/etc/ossec.conf`
- Windows: `C:\Program Files (x86)\ossec-agent\ossec.conf`

**Ví dụ cấu hình cơ bản:**
```xml
<ossec_config>
  <!-- Server configuration -->
  <client>
    <server>
      <address>10.0.0.4</address>
      <port>1514</port>
      <protocol>tcp</protocol>
    </server>
  </client>

  <!-- Log collection -->
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/messages</location>
  </localfile>
  
  <localfile>
    <log_format>apache</log_format>
    <location>/var/log/httpd/access_log</location>
  </localfile>

  <!-- File Integrity Monitoring -->
  <syscheck>
    <directories check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
    <directories check_all="yes">/home</directories>
    <ignore>/etc/mtab</ignore>
    <frequency>43200</frequency>
  </syscheck>

  <!-- Rootcheck -->
  <rootcheck>
    <disabled>no</disabled>
    <check_unixaudit>yes</check_unixaudit>
    <check_files>yes</check_files>
    <check_trojans>yes</check_trojans>
    <check_dev>yes</check_dev>
    <check_sys>yes</check_sys>
    <check_pids>yes</check_pids>
    <check_ports>yes</check_ports>
    <check_if>yes</check_if>
    <frequency>43200</frequency>
  </rootcheck>
</ossec_config>
```

### 4.3 Quản lý Agents từ Manager

```bash
# List tất cả agents
/var/ossec/bin/agent_control -l

# Xem status của một agent cụ thể
/var/ossec/bin/agent_control -i 001

# Remove agent
/var/ossec/bin/manage_agents -r 001

# Restart agent từ xa
/var/ossec/bin/agent_control -R 001
```

---

## PHẦN 5: DECODERS VÀ RULES

### 5.1 Hiểu về Decoders

Wazuh sử dụng decoders để trích xuất thông tin từ các log messages. Decoders hoạt động trong hai giai đoạn:
- **Pre-decoding**: Trích xuất thông tin chung (timestamp, hostname, program name)
- **Decoding**: Parse và trích xuất các fields cụ thể

### 5.2 Tạo Custom Decoder

**File**: `/var/ossec/etc/decoders/local_decoder.xml`

**Ví dụ decoder cho custom application:**
```xml
<!-- Root decoder - khớp với pattern chung -->
<decoder name="custom-app">
  <prematch>^CustomApp: </prematch>
</decoder>

<!-- Child decoder - trích xuất fields -->
<decoder name="custom-app-login">
  <parent>custom-app</parent>
  <regex>User '(\S+)' logged in from '(\S+)'</regex>
  <order>user, srcip</order>
</decoder>

<!-- Decoder cho failed login -->
<decoder name="custom-app-login-failed">
  <parent>custom-app</parent>
  <regex>Failed login for user '(\S+)' from '(\S+)'</regex>
  <order>user, srcip</order>
</decoder>
```

**Ví dụ phức tạp hơn - Fortigate logs:**
```xml
<!-- Root decoder -->
<decoder name="fortigate-custom">
  <prematch>^date=\d\d\d\d-\d\d-\d\d time=\d\d:\d\d:\d\d devname="\S+"</prematch>
</decoder>

<!-- Child decoder trích xuất multiple fields -->
<decoder name="fortigate-custom-fields">
  <parent>fortigate-custom</parent>
  <regex>^date=(\d\d\d\d-\d\d-\d\d) time=(\d\d:\d\d:\d\d) devname="(\S+)" devid="(\S+)" logid="(\S+)" type="(\S+)" subtype="(\S+)"</regex>
  <order>date, time, devname, devid, logid, type, subtype</order>
</decoder>

<!-- Decoder cho traffic logs -->
<decoder name="fortigate-custom-traffic">
  <parent>fortigate-custom</parent>
  <regex>srcip=(\S+) dstip=(\S+) srcport=(\d+) dstport=(\d+) action="(\S+)"</regex>
  <order>srcip, dstip, srcport, dstport, action</order>
</decoder>
```

### 5.3 Tạo Custom Rules

**File**: `/var/ossec/etc/rules/local_rules.xml`

**Ví dụ rules cơ bản:**
```xml
<group name="custom_app,">
  <!-- Rule cha - level 0 không generate alert -->
  <rule id="100000" level="0">
    <decoded_as>custom-app</decoded_as>
    <description>Custom application messages</description>
  </rule>

  <!-- Successful login -->
  <rule id="100001" level="3">
    <if_sid>100000</if_sid>
    <regex>logged in</regex>
    <description>Successful login to custom app</description>
  </rule>

  <!-- Failed login -->
  <rule id="100002" level="5">
    <if_sid>100000</if_sid>
    <regex>Failed login</regex>
    <description>Failed login attempt to custom app</description>
  </rule>

  <!-- Multiple failed logins -->
  <rule id="100003" level="10" frequency="3" timeframe="120">
    <if_matched_sid>100002</if_matched_sid>
    <same_srcip />
    <description>Multiple failed login attempts from same IP</description>
  </rule>
</group>
```

**Rules cho Fortigate:**
```xml
<group name="fortigate,firewall,">
  <!-- Base rule -->
  <rule id="200000" level="0">
    <decoded_as>fortigate-custom</decoded_as>
    <description>Fortigate firewall messages</description>
  </rule>

  <!-- Traffic allowed -->
  <rule id="200001" level="3">
    <if_sid>200000</if_sid>
    <field name="action">accept</field>
    <description>Traffic allowed by Fortigate</description>
  </rule>

  <!-- Traffic blocked -->
  <rule id="200002" level="5">
    <if_sid>200000</if_sid>
    <field name="action">deny|drop</field>
    <description>Traffic blocked by Fortigate</description>
  </rule>

  <!-- Port scan detection -->
  <rule id="200003" level="10" frequency="20" timeframe="60">
    <if_matched_sid>200002</if_matched_sid>
    <same_srcip />
    <different_dstport />
    <description>Possible port scan detected</description>
  </rule>
</group>
```

### 5.4 Test Decoders và Rules

```bash
# Chạy wazuh-logtest
/var/ossec/bin/wazuh-logtest

# Paste log message để test
# Ví dụ:
# CustomApp: User 'john' logged in from '192.168.1.100'

# Output sẽ hiển thị:
# Phase 1: Pre-decoding
# Phase 2: Decoding (fields được extract)
# Phase 3: Rule matching

# Restart manager sau khi thay đổi
systemctl restart wazuh-manager
```

---

## PHẦN 6: CÁC TÍNH NĂNG NÂNG CAO

### 6.1 File Integrity Monitoring (FIM)

**Cấu hình FIM chi tiết:**
```xml
<syscheck>
  <!-- Directories to monitor -->
  <directories check_all="yes" realtime="yes">/etc</directories>
  <directories check_all="yes" check_sum="sha256">/usr/bin,/usr/sbin</directories>
  <directories check_owner="yes" check_group="yes" check_perm="yes">/var/www</directories>
  
  <!-- Windows specific -->
  <directories check_all="yes">C:\Windows\System32</directories>
  <directories recursion_level="3">C:\Users</directories>
  
  <!-- Registry monitoring (Windows) -->
  <windows_registry>HKEY_LOCAL_MACHINE\Software</windows_registry>
  <windows_registry arch="both">HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services</windows_registry>
  
  <!-- Exclusions -->
  <ignore>/etc/mtab</ignore>
  <ignore>/etc/random-seed</ignore>
  <ignore type="sregex">.log$|.tmp$</ignore>
  
  <!-- Frequency (seconds) -->
  <frequency>43200</frequency>
  
  <!-- Who-data monitoring (Linux only, requires Audit) -->
  <directories check_all="yes" whodata="yes">/home</directories>
</syscheck>
```

### 6.2 Vulnerability Detection

**Cấu hình trong ossec.conf:**
```xml
<vulnerability-detector>
  <enabled>yes</enabled>
  <interval>5m</interval>
  <run_on_start>yes</run_on_start>
  
  <!-- Operating systems -->
  <provider name="canonical">
    <enabled>yes</enabled>
    <os>trusty</os>
    <os>xenial</os>
    <os>bionic</os>
    <os>focal</os>
    <os>jammy</os>
    <update_interval>1h</update_interval>
  </provider>
  
  <provider name="redhat">
    <enabled>yes</enabled>
    <os>7</os>
    <os>8</os>
    <os>9</os>
    <update_interval>1h</update_interval>
  </provider>
  
  <provider name="nvd">
    <enabled>yes</enabled>
    <update_interval>1h</update_interval>
  </provider>
</vulnerability-detector>
```

### 6.3 Security Configuration Assessment (SCA)

**Policies mặc định:**
- CIS benchmarks cho các OS phổ biến
- PCI DSS requirements
- HIPAA compliance
- NIST 800-53 controls

**Custom SCA policy ví dụ:**
```yaml
# /var/ossec/etc/shared/default/sca/custom_policy.yml
policy:
  id: "custom_security_policy"
  file: "custom_policy.yml"
  name: "Custom Security Policy"
  description: "Custom security checks for our organization"
  references:
    - https://company.com/security-policy

requirements:
  title: "Check that the system meets custom requirements"
  description: "Requirements for custom security policy"
  condition: any
  rules:
    - 'c:uname -r -> r:^5\..*'
    - 'c:uname -r -> r:^4\..*'

checks:
  - id: 10000
    title: "Ensure custom service is not installed"
    description: "The custom service should not be present"
    condition: none
    rules:
      - 'c:systemctl list-unit-files -> r:custom-service'
      - 'd:/etc/custom-service'
      - 'f:/usr/bin/custom-service'
    
  - id: 10001
    title: "Ensure SSH MaxAuthTries is set to 4 or less"
    condition: all
    rules:
      - 'f:/etc/ssh/sshd_config -> !r:^# && r:MaxAuthTries\s*\t*(\d+) compare <= 4'
```

### 6.4 Active Response

**Cấu hình Active Response:**
```xml
<!-- Trong ossec.conf trên Manager -->
<ossec_config>
  <command>
    <name>block-ip</name>
    <executable>firewall-drop</executable>
    <timeout_allowed>yes</timeout_allowed>
  </command>

  <command>
    <name>disable-account</name>
    <executable>disable-account</executable>
  </command>

  <!-- Block IP sau 3 failed login attempts -->
  <active-response>
    <command>block-ip</command>
    <location>local</location>
    <level>10</level>
    <timeout>600</timeout>
  </active-response>

  <!-- Disable account khi phát hiện malware -->
  <active-response>
    <command>disable-account</command>
    <location>defined-agent</location>
    <agent_id>001,002</agent_id>
    <rules_id>100500</rules_id>
  </active-response>
</ossec_config>
```

**Custom Active Response script:**
```bash
#!/bin/bash
# /var/ossec/active-response/bin/custom-block.sh

ACTION=$1
USER=$2
IP=$3
ALERTID=$4
RULEID=$5

if [ "$ACTION" = "add" ]; then
    # Block the IP
    iptables -I INPUT -s $IP -j DROP
    echo "$(date) - Blocked IP $IP due to rule $RULEID" >> /var/log/wazuh-blocks.log
elif [ "$ACTION" = "delete" ]; then
    # Unblock the IP
    iptables -D INPUT -s $IP -j DROP
    echo "$(date) - Unblocked IP $IP" >> /var/log/wazuh-blocks.log
fi
```

### 6.5 Docker Container Security

**Cấu hình Docker monitoring:**
```xml
<ossec_config>
  <wodle name="docker-listener">
    <disabled>no</disabled>
    <interval>10m</interval>
    <attempts>5</attempts>
    <run_on_start>yes</run_on_start>
  </wodle>

  <!-- Monitor Docker logs -->
  <localfile>
    <log_format>docker</log_format>
    <location>/var/lib/docker/containers/*/*-json.log</location>
  </localfile>
</ossec_config>
```

### 6.6 Cloud Security Monitoring

**AWS Integration:**
```xml
<wodle name="aws-s3">
  <disabled>no</disabled>
  <interval>5m</interval>
  <run_on_start>yes</run_on_start>
  
  <bucket type="cloudtrail">
    <name>my-cloudtrail-bucket</name>
    <aws_profile>default</aws_profile>
    <only_logs_after>2024-01-01</only_logs_after>
  </bucket>
  
  <bucket type="guardduty">
    <name>my-guardduty-bucket</name>
    <aws_profile>default</aws_profile>
  </bucket>
  
  <bucket type="config">
    <name>my-config-bucket</name>
    <aws_profile>default</aws_profile>
  </bucket>
</wodle>
```

**Azure Integration:**
```xml
<wodle name="azure-logs">
  <disabled>no</disabled>
  <interval>5m</interval>
  <run_on_start>yes</run_on_start>
  
  <resource>
    <name>activity_logs</name>
    <authentication>
      <tenant_id>YOUR_TENANT_ID</tenant_id>
      <application_id>YOUR_APP_ID</application_id>
      <secret>YOUR_APP_SECRET</secret>
    </authentication>
  </resource>
</wodle>
```

---

## PHẦN 7: TÍCH HỢP VÀ MỞ RỘNG

### 7.1 Tích hợp với Third-Party Tools

#### VirusTotal Integration
```xml
<integration>
  <name>virustotal</name>
  <api_key>YOUR_VIRUSTOTAL_API_KEY</api_key>
  <rule_id>100200,100201</rule_id>
  <alert_format>json</alert_format>
</integration>
```

#### Slack Integration
```xml
<integration>
  <name>slack</name>
  <hook_url>https://hooks.slack.com/services/YOUR/WEBHOOK/URL</hook_url>
  <level>10</level>
  <alert_format>json</alert_format>
</integration>
```

#### Custom Integration Script
```python
#!/usr/bin/env python3
# /var/ossec/integrations/custom-integration.py

import json
import sys
import requests

def main():
    # Read the alert from stdin
    alert_json = sys.stdin.read()
    alert = json.loads(alert_json)
    
    # Extract relevant information
    rule_id = alert['rule']['id']
    description = alert['rule']['description']
    agent_name = alert['agent']['name']
    
    # Send to external system
    webhook_url = "https://api.external.com/alerts"
    payload = {
        'rule_id': rule_id,
        'description': description,
        'agent': agent_name,
        'timestamp': alert['timestamp']
    }
    
    response = requests.post(webhook_url, json=payload)
    
    if response.status_code != 200:
        sys.exit(1)
    
    sys.exit(0)

if __name__ == "__main__":
    main()
```

### 7.2 Wazuh Cluster Configuration

**Master node configuration:**
```xml
<cluster>
  <name>wazuh-cluster</name>
  <node_name>master-node</node_name>
  <node_type>master</node_type>
  <key>supersecretkey123456789012345678</key>
  <port>1516</port>
  <bind_addr>0.0.0.0</bind_addr>
  <nodes>
    <node>10.0.0.5</node>
    <node>10.0.0.6</node>
  </nodes>
  <hidden>no</hidden>
  <disabled>no</disabled>
</cluster>
```

**Worker node configuration:**
```xml
<cluster>
  <name>wazuh-cluster</name>
  <node_name>worker-01</node_name>
  <node_type>worker</node_type>
  <key>supersecretkey123456789012345678</key>
  <port>1516</port>
  <bind_addr>0.0.0.0</bind_addr>
  <nodes>
    <node>10.0.0.4</node>
  </nodes>
  <hidden>no</hidden>
  <disabled>no</disabled>
</cluster>
```

### 7.3 API Usage Examples

```bash
# Get API token
TOKEN=$(curl -u username:password -k -X POST "https://localhost:55000/security/user/authenticate" | jq -r '.data.token')

# List all agents
curl -k -X GET "https://localhost:55000/agents" -H "Authorization: Bearer $TOKEN"

# Get specific agent info
curl -k -X GET "https://localhost:55000/agents/001" -H "Authorization: Bearer $TOKEN"

# Get recent alerts
curl -k -X GET "https://localhost:55000/alerts?pretty=true&limit=5" -H "Authorization: Bearer $TOKEN"

# Restart an agent
curl -k -X PUT "https://localhost:55000/agents/001/restart" -H "Authorization: Bearer $TOKEN"
```

**Python script sử dụng API:**
```python
#!/usr/bin/env python3
import requests
from base64 import b64encode

# Configuration
API_URL = "https://localhost:55000"
USERNAME = "admin"
PASSWORD = "admin"

# Disable SSL warnings for self-signed certificates
requests.packages.urllib3.disable_warnings()

# Get token
auth = f"{USERNAME}:{PASSWORD}"
login_headers = {'Authorization': f'Basic {b64encode(auth.encode()).decode()}'}
response = requests.post(f"{API_URL}/security/user/authenticate", 
                         headers=login_headers, 
                         verify=False)
token = response.json()['data']['token']

# Use token for subsequent requests
headers = {'Authorization': f'Bearer {token}'}

# Get all agents
agents = requests.get(f"{API_URL}/agents", headers=headers, verify=False)
print("Agents:", agents.json())

# Get alerts summary
alerts = requests.get(f"{API_URL}/alerts/summary", headers=headers, verify=False)
print("Alerts Summary:", alerts.json())
```

---

## PHẦN 8: MONITORING VÀ ALERTING

### 8.1 Command Monitoring

**Monitor system resources:**
```xml
<localfile>
  <log_format>full_command</log_format>
  <command>df -h | grep -v tmpfs</command>
  <frequency>300</frequency>
  <alias>disk_usage</alias>
</localfile>

<localfile>
  <log_format>full_command</log_format>
  <command>free -m | grep Mem</command>
  <frequency>300</frequency>
  <alias>memory_usage</alias>
</localfile>

<localfile>
  <log_format>full_command</log_format>
  <command>uptime | awk -F'load average:' '{print $2}'</command>
  <frequency>300</frequency>
  <alias>load_average</alias>
</localfile>
```

**Monitor specific processes:**
```xml
<!-- Linux -->
<localfile>
  <log_format>full_command</log_format>
  <command>ps aux | grep -E "(nginx|apache2)" | grep -v grep</command>
  <frequency>120</frequency>
  <alias>web_server_processes</alias>
</localfile>

<!-- Windows -->
<localfile>
  <log_format>full_command</log_format>
  <command>powershell "Get-Process | Where-Object {$_.ProcessName -match 'chrome|firefox'}"</command>
  <frequency>120</frequency>
  <alias>browser_processes</alias>
</localfile>
```

### 8.2 Alert Management

**Email alerts configuration:**
```xml
<ossec_config>
  <global>
    <email_notification>yes</email_notification>
    <email_to>security@company.com</email_to>
    <smtp_server>mail.company.com</smtp_server>
    <email_from>wazuh@company.com</email_from>
    <email_idsname>Wazuh</email_idsname>
  </global>
  
  <alerts>
    <log_alert_level>3</log_alert_level>
    <email_alert_level>7</email_alert_level>
  </alerts>

  <!-- Email alerts cho specific rules -->
  <email_alerts>
    <email_to>critical@company.com</email_to>
    <level>12</level>
    <do_not_delay />
  </email_alerts>
  
  <email_alerts>
    <email_to>compliance@company.com</email_to>
    <group>pci_dss,gdpr</group>
  </email_alerts>
</ossec_config>
```

### 8.3 Custom Alert Format

```xml
<ossec_config>
  <alerts>
    <use_custom_alert_format>yes</use_custom_alert_format>
  </alerts>
</ossec_config>

<custom_alert_format>
  Alert Time: $TIMESTAMP
  Alert Level: $ALERTLEVEL
  Rule ID: $RULEID
  Description: $RULEDESCRIPTION
  Agent: $HOSTNAME ($AGENTNAME)
  Source IP: $SRCIP
  User: $USER
  Full Log: $FULLLOG
</custom_alert_format>
```

### 8.4 Syslog Output

```xml
<ossec_config>
  <syslog_output>
    <server>10.0.0.100</server>
    <port>514</port>
    <level>7</level>
    <format>json</format>
  </syslog_output>
  
  <syslog_output>
    <server>siem.company.com</server>
    <port>5514</port>
    <level>10</level>
    <group>authentication_failure,attacks</group>
  </syslog_output>
</ossec_config>
```

---

## PHẦN 9: BEST PRACTICES VÀ TỐI ƯU

### 9.1 Performance Tuning

#### Wazuh Indexer Optimization
```yaml
# /etc/wazuh-indexer/opensearch.yml

# Heap size (50% RAM, max 32GB)
# Edit /etc/wazuh-indexer/jvm.options
-Xms16g
-Xmx16g

# Cluster settings
cluster.name: wazuh-cluster
node.name: indexer-01
discovery.seed_hosts: ["10.0.0.1", "10.0.0.2", "10.0.0.3"]
cluster.initial_master_nodes: ["indexer-01", "indexer-02", "indexer-03"]

# Performance settings
indices.memory.index_buffer_size: 30%
indices.fielddata.cache.size: 40%
indices.queries.cache.size: 20%

# Thread pools
thread_pool.search.size: 20
thread_pool.search.queue_size: 1000
thread_pool.write.size: 10
thread_pool.write.queue_size: 500
```

#### Wazuh Manager Optimization
```xml
<!-- /var/ossec/etc/internal_options.conf -->
analysisd.max_threads=8
analysisd.default_timeframe=360
analysisd.stats_maxdiff=999000
analysisd.stats_mindiff=250000
analysisd.stats_percent_diff=150
analysisd.fts_min_size_for_diff=100

logcollector.max_lines_per_second=500
logcollector.max_files_monitored=1000

remoted.worker_pool=8
remoted.queue_size=262144
```

#### Agent Optimization
```xml
<ossec_config>
  <!-- Reduce FIM frequency for non-critical directories -->
  <syscheck>
    <frequency>86400</frequency>
    <directories check_all="yes">/home</directories>
  </syscheck>
  
  <!-- Use ignore lists -->
  <syscheck>
    <ignore type="sregex">.log$|.tmp$|.cache</ignore>
  </syscheck>
  
  <!-- Limit log collection rate -->
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/application.log</location>
    <out_format>json</out_format>
    <max-lines>500</max-lines>
  </localfile>
</ossec_config>
```

### 9.2 Security Best Practices

#### 1. Secure Communication
```bash
# Generate strong authd password
openssl rand -hex 32 > /var/ossec/etc/authd.pass

# Configure TLS for authd
/var/ossec/bin/wazuh-authd -P -g agents -k /var/ossec/etc/sslmanager.key -x /var/ossec/etc/sslmanager.cert
```

#### 2. Access Control
```bash
# Create custom user with limited permissions
/var/ossec/bin/wazuh-api-user add analyst -p StrongPassword123!

# Configure API RBAC
cat > /var/ossec/api/configuration/security/rbac.json << EOF
{
  "analyst": {
    "agents": ["read"],
    "alerts": ["read"],
    "rules": ["read"],
    "decoders": ["read"]
  }
}
EOF
```

#### 3. Hardening Configuration
```xml
<ossec_config>
  <!-- Limit agent self-registration -->
  <auth>
    <disabled>no</disabled>
    <port>1515</port>
    <use_source_ip>yes</use_source_ip>
    <purge>yes</purge>
    <use_password>yes</use_password>
    <limit_maxagents>yes</limit_maxagents>
    <ciphers>HIGH:!ADH:!EXP:!MD5:!RC4:!3DES:!CAMELLIA:@STRENGTH</ciphers>
  </auth>
</ossec_config>
```

### 9.3 Backup and Recovery

#### Backup Script
```bash
#!/bin/bash
# /usr/local/bin/wazuh-backup.sh

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backup/wazuh"
mkdir -p $BACKUP_DIR

# Backup Wazuh configuration
tar czf $BACKUP_DIR/wazuh-config-$DATE.tar.gz \
  /var/ossec/etc \
  /var/ossec/rules \
  /var/ossec/decoders \
  /var/ossec/queue/agent-info

# Backup Wazuh indexer data
tar czf $BACKUP_DIR/wazuh-indexer-$DATE.tar.gz \
  /var/lib/wazuh-indexer

# Backup certificates
tar czf $BACKUP_DIR/wazuh-certs-$DATE.tar.gz \
  /etc/wazuh-indexer/certs \
  /etc/filebeat/certs \
  /etc/wazuh-dashboard/certs

# Rotate old backups (keep last 30 days)
find $BACKUP_DIR -type f -mtime +30 -delete

echo "Backup completed: $BACKUP_DIR/*-$DATE.tar.gz"
```

#### Recovery Procedure
```bash
# Stop services
systemctl stop wazuh-manager wazuh-indexer wazuh-dashboard filebeat

# Restore configuration
tar xzf /backup/wazuh/wazuh-config-20240101_120000.tar.gz -C /

# Restore indexer data
tar xzf /backup/wazuh/wazuh-indexer-20240101_120000.tar.gz -C /

# Restore certificates
tar xzf /backup/wazuh/wazuh-certs-20240101_120000.tar.gz -C /

# Start services
systemctl start wazuh-indexer
sleep 30
systemctl start wazuh-manager filebeat wazuh-dashboard
```

### 9.4 Monitoring Wazuh Health

```bash
#!/bin/bash
# /usr/local/bin/wazuh-health-check.sh

# Check services
services=("wazuh-manager" "wazuh-indexer" "wazuh-dashboard" "filebeat")
for service in "${services[@]}"; do
  if ! systemctl is-active --quiet $service; then
    echo "ERROR: $service is not running"
    systemctl status $service
  fi
done

# Check disk space
DISK_USAGE=$(df -h /var/ossec | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 80 ]; then
  echo "WARNING: Disk usage is ${DISK_USAGE}%"
fi

# Check Wazuh indexer cluster health
CLUSTER_HEALTH=$(curl -s -XGET "https://localhost:9200/_cluster/health" -u admin:admin -k | jq -r '.status')
if [ "$CLUSTER_HEALTH" != "green" ]; then
  echo "WARNING: Cluster health is $CLUSTER_HEALTH"
fi

# Check agent connectivity
DISCONNECTED=$(/var/ossec/bin/agent_control -l | grep -c "Disconnected")
if [ $DISCONNECTED -gt 0 ]; then
  echo "WARNING: $DISCONNECTED agents are disconnected"
fi
```

---

## PHẦN 10: TROUBLESHOOTING

### 10.1 Common Issues and Solutions

#### Agent không kết nối được
```bash
# Kiểm tra firewall
iptables -L -n | grep 1514
ufw status | grep 1514

# Kiểm tra agent key
/var/ossec/bin/manage_agents -l

# Test connectivity
nc -zv MANAGER_IP 1514
telnet MANAGER_IP 1514

# Check logs
tail -f /var/ossec/logs/ossec.log | grep ERROR
```

#### High CPU Usage
```bash
# Identify process
top -c | grep wazuh
htop -F wazuh

# Check analysis queue
ls -la /var/ossec/queue/alerts/ | wc -l
ls -la /var/ossec/queue/diff/ | wc -l

# Review expensive rules
grep -E "frequency|timeframe" /var/ossec/etc/rules/*.xml

# Disable unnecessary features temporarily
/var/ossec/bin/wazuh-control stop wazuh-modulesd
/var/ossec/bin/wazuh-control stop wazuh-syscheckd
```

#### Disk Space Issues
```bash
# Check disk usage
du -sh /var/ossec/*
df -h /var/ossec

# Clean old logs
find /var/ossec/logs/ -type f -mtime +30 -delete
find /var/ossec/logs/archives/ -type f -mtime +90 -delete

# Configure log rotation
cat > /etc/logrotate.d/wazuh << EOF
/var/ossec/logs/ossec.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    postrotate
        /var/ossec/bin/wazuh-control reload
    endscript
}
EOF
```

#### Indexer Performance Issues
```bash
# Check indices size
curl -XGET "localhost:9200/_cat/indices?v" -u admin:admin -k

# Delete old indices
curl -XDELETE "localhost:9200/wazuh-alerts-3.x-2023.01.*" -u admin:admin -k

# Configure index lifecycle management
curl -XPUT "localhost:9200/_ilm/policy/wazuh-lifecycle" -H 'Content-Type: application/json' -d '{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "7d",
            "max_size": "50GB"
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
}' -u admin:admin -k
```

### 10.2 Useful Commands

```bash
# === Service Management ===
systemctl status wazuh-manager
systemctl restart wazuh-manager
systemctl stop wazuh-manager
systemctl start wazuh-manager

# === Log Analysis ===
# View main log
tail -f /var/ossec/logs/ossec.log

# View alerts
tail -f /var/ossec/logs/alerts/alerts.json | jq '.'

# Search specific alerts
grep "rule_id\":\"5501" /var/ossec/logs/alerts/alerts.json

# === Agent Management ===
# List all agents
/var/ossec/bin/agent_control -l

# Agent details
/var/ossec/bin/agent_control -i 001

# Remove agent
/var/ossec/bin/manage_agents -r 001

# Restart specific agent
/var/ossec/bin/agent_control -R 001

# === Testing ===
# Test configuration
/var/ossec/bin/wazuh-logtest

# Test rules
/var/ossec/bin/wazuh-regex

# Verify configuration
/var/ossec/bin/verify-agent-conf

# === Cluster Management ===
# Cluster status
/var/ossec/bin/cluster_control -l

# Cluster nodes
/var/ossec/bin/cluster_control -n

# Cluster agents
/var/ossec/bin/cluster_control -a

# === Performance ===
# Check queues
ls -la /var/ossec/queue/alerts/ | wc -l
ls -la /var/ossec/queue/syscheck/ | wc -l

# Database integrity
/var/ossec/bin/wazuh-db integrity
```

### 10.3 Debug Mode

```bash
# Enable debug mode for specific component
echo "wazuh_modules.debug=2" >> /var/ossec/etc/local_internal_options.conf
echo "analysisd.debug=2" >> /var/ossec/etc/local_internal_options.conf

# Restart to apply
systemctl restart wazuh-manager

# View debug logs
tail -f /var/ossec/logs/ossec.log | grep -i debug

# Disable debug mode
sed -i '/debug=2/d' /var/ossec/etc/local_internal_options.conf
systemctl restart wazuh-manager
```

---

## KẾT LUẬN

Wazuh là một giải pháp SIEM/XDR mã nguồn mở vô cùng mạnh mẽ, phù hợp cho cả môi trường doanh nghiệp lẫn cá nhân. Với khả năng mở rộng tốt, tích hợp đa dạng và cộng đồng hỗ trợ mạnh mẽ, Wazuh là lựa chọn tuyệt vời cho việc xây dựng Security Operations Center (SOC).

### Lộ trình học Wazuh

1. **Beginner (1-2 tuần)**
   - Cài đặt all-in-one
   - Hiểu các components cơ bản
   - Deploy agents
   - Xem và hiểu alerts

2. **Intermediate (1-2 tháng)**
   - Viết custom decoders và rules
   - Cấu hình FIM và SCA
   - Tích hợp với external tools
   - Active response

3. **Advanced (3-6 tháng)**
   - Distributed deployment
   - Cluster configuration
   - Performance tuning
   - Custom integrations
   - Compliance reporting

4. **Expert (6+ tháng)**
   - Complex architectures
   - Custom development
   - Contributing to Wazuh project
   - Training và mentoring

### Resources bổ sung

- **Documentation**: https://documentation.wazuh.com
- **GitHub**: https://github.com/wazuh/wazuh
- **Community**: https://groups.google.com/g/wazuh
- **Slack**: https://wazuh.slack.com
- **Blog**: https://wazuh.com/blog/

---

*Document được tạo bởi: [Your Name]*  
*Ngày cập nhật: [Current Date]*  
*Version: 1.0*  
*License: Creative Commons Attribution 4.0*

---

## Đóng góp

Nếu bạn muốn đóng góp vào tài liệu này, vui lòng:
1. Fork repository
2. Tạo branch mới cho feature/fix
3. Commit changes
4. Push to branch
5. Tạo Pull Request

## Liên hệ

- Email: [your.email@example.com]
- GitHub: [your-github-username]
- LinkedIn: [your-linkedin]

---

**Happy Monitoring với Wazuh! 🛡️**
