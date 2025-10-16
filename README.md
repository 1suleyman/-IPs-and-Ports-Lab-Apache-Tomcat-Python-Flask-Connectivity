# 🌐 IPs and Ports Lab – Apache Tomcat & Python Flask Connectivity

In this lab, I learned how to configure **Apache Tomcat** and a **Python Flask app** to run on specific IP addresses and ports, manage connectivity between multiple servers, and troubleshoot binding issues using Linux networking and process tools.

---

## 📋 Lab Overview

**Goal:**

* Configure Apache Tomcat to listen on a custom port (9090)
* Edit a Flask app’s host and port bindings
* Run Flask in the background using `nohup`
* Test connectivity between Host01 and App01 servers

**Learning Outcomes:**

* Modify configuration files for port and IP binding
* Use `sed` to batch-edit XML and Python files
* Deploy and run Flask apps in the background
* Troubleshoot network reachability using `curl`
* Understand `0.0.0.0`, `127.0.0.1`, and external IP bindings

---

## 🛠 Step-by-Step Journey

### **Step 1: Run Apache Tomcat on All IP Interfaces and Port 9090**

Apache Tomcat was pre-installed in:

```
/opt/apache-tomcat-8.5.53
```

**Task:** Modify the `server.xml` file to change Tomcat’s port from `8080` → `9090`.

```bash
cd /opt/apache-tomcat-8.5.53
sudo sed -i 's/8080/9090/g' /opt/apache-tomcat-8.5.53/conf/server.xml
```

✅ Updated all occurrences of `8080` to `9090`.

**Start Tomcat:**

```bash
sudo /opt/apache-tomcat-8.5.53/bin/startup.sh
```

✅ Tomcat started successfully and is now accessible on **port 9090**.

---

### **Step 2: Identify IP and Port for Flask App**

**Task:** Check which IP and port the Flask app uses.

```bash
ssh app01
cat /opt/simple-web-app-flask/app.py
```

**Result:**

```python
app.run(host='0.0.0.0', port=8080)
```

✅ Flask app currently listens on **all IPs (0.0.0.0)** and **port 8080**.

---

### **Step 3: Reconfigure Flask App to Run on localhost:5000**

**Task:** Change host and port in the Flask `app.py` file.

```bash
sudo vi /opt/simple-web-app-flask/app.py
```

Modify:

```python
app.run(host='127.0.0.1', port=5000)
```

**Alternative using `sed`:**

```bash
sudo sed -i 's/0.0.0.0/127.0.0.1/g; s/8080/5000/g' /opt/simple-web-app-flask/app.py
```

✅ Flask now bound to **localhost (127.0.0.1)** and **port 5000**.

---

### **Step 4: Run Flask App in Background with `nohup`**

`nohup` (No Hang Up) ensures the process keeps running even after logout.

```bash
cd /opt/simple-web-app-flask
nohup python3 app.py &
```

✅ Flask started successfully in background mode.

💡 *Use `&` to run in background, `nohup` to keep alive after logout.*

---

### **Step 5: Verify Host Accessibility**

**Question:**
Is **Apache Tomcat (Host01)** accessible from **App01**?

✅ **Yes**, Tomcat (port 9090) is accessible from App01.

**Question:**
Is **Flask App (App01)** accessible from **Host01**?

❌ **No**, because Flask was bound to `127.0.0.1`, which only allows local connections.

---

### **Step 6: Make Flask App Reachable Externally**

To make Flask reachable from outside (e.g. Host01), bind it to **all interfaces** (`0.0.0.0`).

```bash
sudo vi /opt/simple-web-app-flask/app.py
```

Change:

```python
app.run(host='0.0.0.0', port=5000)
```

Restart Flask:

```bash
sudo pkill python3
nohup python3 app.py &
```

✅ Flask app now reachable from Host01 via:

```
http://app01:5000
```

---

### **Step 7: Fix External Access via Specific IP**

**Problem:**
`curl app01:5000` works, but `curl 172.16.239.30:5000` doesn’t.

**Solution:** Replace IP binding again to ensure it listens on all IPs.

```bash
sudo sed -i 's/172.16.239.30/0.0.0.0/g' /opt/simple-web-app-flask/app.py
sudo pkill python3
nohup python3 app.py &
```

✅ Verified both:

```bash
curl app01:5000
curl 172.16.239.30:5000
```

Output:

```
Welcome!
```

🏁 **End of Lab**

---

## ✅ Key Commands Summary

| Task                    | Command                                         |
| ----------------------- | ----------------------------------------------- |
| Change Tomcat port      | `sudo sed -i 's/8080/9090/g' server.xml`        |
| Start Tomcat            | `sudo /opt/apache-tomcat-8.5.53/bin/startup.sh` |
| Edit Flask config       | `sudo vi /opt/simple-web-app-flask/app.py`      |
| Run Flask in background | `nohup python3 app.py &`                        |
| Kill Flask process      | `sudo pkill python3`                            |
| Test app connectivity   | `curl <hostname>:5000`                          |
| Rebind Flask to all IPs | `sudo sed -i 's/127.0.0.1/0.0.0.0/g' app.py`    |

---

## 💡 Notes / Tips

* `0.0.0.0` → App listens on **all interfaces** (accessible externally).
* `127.0.0.1` → App listens **only locally** (not accessible from other hosts).
* `nohup` keeps your app running even after you close the session.
* Always restart the app after modifying the host or port.
* Use `curl` for quick HTTP response checks between servers.

---

## ✅ References

* [Apache Tomcat Configuration Guide](https://tomcat.apache.org/tomcat-8.5-doc/config/index.html)
* [Flask Deployment Docs](https://flask.palletsprojects.com/en/latest/deploying/)
* [Linux nohup Command Manual](https://man7.org/linux/man-pages/man1/nohup.1.html)
* [cURL Command Guide](https://curl.se/docs/manpage.html)
