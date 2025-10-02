 Monitor System Resources Using Netdata

## 📌 Objective

Install **Netdata** and visualize system and application performance metrics using Docker.

---

## 🛠 Tools Used

* Docker
* Netdata (Official Docker Image)

---

## ⚙️ Steps Followed

1. **Pulled and ran Netdata container:**

   ```bash
   docker run -d --name=netdata -p 19999:19999 --cap-add SYS_PTRACE --security-opt apparmor=unconfined netdata/netdata
   ```

2. **Verified container:**

   ```bash
   docker ps
   ```

3. **Accessed dashboard:**
   

4. **Monitored resources:**

   * CPU usage
   * Memory usage
   * Disk activity
   * Docker containers
   * Alerts and health checks

5. **Captured screenshot** of running dashboard.
<img width="927" height="439" alt="Screenshot 2025-10-02 231846" src="https://github.com/user-attachments/assets/e5a44fbd-fc8e-4134-9003-6f18f7b2d43f" />

<img width="924" height="429" alt="Screenshot 2025-10-02 231840" src="https://github.com/user-attachments/assets/3fe51c59-3c7b-4301-a928-156abba23e87" />
<img width="922" height="445" alt="Screenshot 2025-10-02 231835" src="https://github.com/user-attachments/assets/3250d8d9-a4af-4e5f-b222-8d07b94f7208" />

---
<img width="1102" height="750" alt="Screenshot 2025-10-02 150444" src="https://github.com/user-attachments/assets/b2af77c1-7dad-44c6-9128-146962eb1068" />
<img width="934" height="429" alt="Screenshot 2025-10-02 231819" src="https://github.com/user-attachments/assets/2d242302-0fe6-4807-895e-2af8003e0c7c" />
<img width="930" height="422" alt="Screenshot 2025-10-02 231813" src="https://github.com/user-attachments/assets/722d7eb6-1a5a-4245-a6da-ed3ca4903214" />

## 📸<img width="925" height="432" alt="Screenshot 2025-10-02 231827" src="https://github.com/user-attachments/assets/3d8c2a28-0395-4a5d-b03e-5d7875b8f26c" />
 Screenshot
![Uploading Screenshot 2025-10-02 150444.png…]()

![Netdata Dashboard](./screenshot.png)

---

## 📖 Key Learnings

* Netdata provides **real-time metrics** with very low overhead.
* It is easier to set up compared to Prometheus but more focused on visualization.
* Useful KPIs: CPU, memory, disk usage, container stats, and system alerts.

---

## 🚀 How to Reproduce

1. Install Docker
2. Run the Netdata container (command above)
3. Visit `http://localhost:19999` in browser
