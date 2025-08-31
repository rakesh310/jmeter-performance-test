# Twitter Load Test (JMeter)

This repository contains a JMeter performance test plan to load test **Twitter's home page** at **50 requests per second (RPS)** using **50 virtual users (VUs)**.

## 📄 Test Details
- **Target URL**: `https://twitter.com/`
- **Virtual Users (VUs)**: 50
- **Target Throughput**: ~50 RPS
- **Ramp-up Time**: 5 seconds
- **Reporting**: HTML report via JMeter Dashboard

## 📦 Prerequisites
- [Apache JMeter 5.5+](https://jmeter.apache.org/download_jmeter.cgi) installed
- Java 8+ installed and in your system PATH

## ▶️ Running the Test

### GUI Mode
1. Open JMeter.
2. Go to **File → Open** and select `twitter_load_test_html.jmx`.
3. Click **Start** to run.

### CLI Mode with HTML Report
```bash
jmeter -n -t twitter_load_test_html.jmx -l results.jtl -e -o reports
```
- `results.jtl` → raw test results.
- `reports/` → HTML dashboard folder.
- Open `reports/index.html` in a browser to view the report.

## ⚠️ Notes
- This test hits Twitter's public site, which may have rate limits.
- Use responsibly and avoid excessive load on production services.
- For heavy testing, consider using a staging or mock endpoint.

---
**Author**: Rakesh Kumar
