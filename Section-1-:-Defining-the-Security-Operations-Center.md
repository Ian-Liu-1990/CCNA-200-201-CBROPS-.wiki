# 1. The security operations center(SOC)
* 定義 : **負責網路安全事件監控和意外反映的中央管制中心。**
* 管轄範圍 : 
```JSON
detecting、analyzing and reporting unauthorized or malicious network activity.
```

# 2. Type of Security Operations Centers
## 三個基本型態SOCs:
1. Threat-centric SOCs : **proactively(積極主動的) hunts for malicious threats on network. <u>Focuses on addressing security across the entire attack continuum－before、durning and after an attack</u>**
    1. Before : 
    2. Durning :
    3. After : 
2. Compliance-based SOCs : **<u>Focuses on comparing the posture of network systems to reference configuration templates of standard system builds</u>**
    * 顧名思義 : 時常將現有網路狀態與標準系統構建的參考配置模板進行比較，**找出弱點並加強**!
3. Operational-based SOCs : **<u>monitors the security posture of an organization's internal network</u>**
    * 顧名思義 : 監控組織內部網絡的安全狀況

# 3. SOC Analyst Tools
支撐SOC運作的基礎工具和系統提供以下功能
* Network mapping
* Network monitoring
* Vulnerability detection
* Penetration testing
* Data collection
* Threat and anomaly detection
* Data aggregation and correlation
----------------------------------------
SOC工具集
* **<u>Security Onion</u> : 由<u>Enterprise Log Search and Archive(ELSA)</u> and <u>Elastic Stack Components(ELK)</u>**
* 提供以下功能:
    * Log
    * Full
    * Network security monitoring
    * Instrusion detection system(IDS) capabilities
    * **<u>Snort</u>** : 
    * **<u>Suricata</u>** : 
    * **<u>Zeek(Bro)</u>** : Provides three network security capabilities : 
        * **<u>Traffic logging</u>** : Traffic 捕捉透過流量側錄工具[SPAN( Switched Port Analyzer)](https://medium.com/blacksecurity/cisco-%E6%B5%81%E9%87%8F%E5%81%B4%E9%8C%84%E5%8A%9F%E8%83%BD-span-mirror-port-17f380e404ac)和[TAP](https://www.hantac.com.tw/news-detail/tap-vs-span.htm)Port
        * **<u>Automated analysis</u>**: Traffic分析使用Bro腳本。
        * **<u>File extraction</u>**: 擷取和重組多樣化檔案類型。

```JSON
【Snort】:【Rules-Driven】
network intrusion detection system(NIDS) and network intrusion prevention system(NIPS) that performs 【real-time】 
threat detection and generates alerts when threats are detected. NIPS inline mode is not supported within Security Onion.

【Suricata】:【Script-Driven】
NIDS/NIPS threat detection engine for analyzing traffic and generating alerts. Also, NIPS is not supported within Security Onion.

【Zeek(Bro)】
A 【Protocol Parsing】engine.
```
* **<u>Wazuh (OSSEC)</u>** : **<u>【Host-based主機型】intrusion detection system(HIDS)</u>**，取代OSSEC，is uesed to monitor and defend Security Onion.
* **<u>Netsniff-ng</u> : 透過<u>SPAN、TAP port或packet broker</u>網路流量捕捉** 
* **<u>Sysmon</u>** : <u>[windows system service](https://www.netadmin.com.tw/netadmin/zh-tw/technology/111D82A739524049A739DE9B518574AD)作為監視作業系統事件日誌和系統活動</u>
* **<u>Syslog-ng</u>** : [Linux系統預設的日誌守護程式](https://iter01.com/68141.html)，log daemon(背景程式) and collect inputs from a wide range of sources 
* **<u>Network analyst tools</u>**
    * **<u>Wireshark</u>** :
    * **<u>Sguil</u>** :
    * **<u>Squert</u>** :
    * **<u>NetworkMiner</u>** :
    * **<u>CyberChef</u>** :
    * **<u>CapMe</u>** : 
* **<u></u>**
* **<u></u>**

---------------------------------------
# 4. Data Analytics
* SOC's Tier 1 :
* SOC's Tier 2 :
## 1. Log Mining
一個日誌紀錄一個系統所有活動發生的相關紀錄。**日誌可以來自【網路設備(防火牆、伺服器、路由器、資料庫和應用程式)】。**






