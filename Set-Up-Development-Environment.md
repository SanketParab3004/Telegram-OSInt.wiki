### **Set Up Development Environment**  

This page provides detailed instructions to configure your local development environment for the **Telegram OSINT for Cyber Threat Intelligence Analysis** project. Follow these steps to ensure seamless integration and functionality.

---

#### **Overview**  
The development setup ensures you can run and modify the project locally. This includes configuring Python dependencies, Telegram API access, proxy support, and optional Elasticsearch/Kibana for data visualization.

---

#### **Cloning the Repository**  

1. Clone the repository from your GitHub account:  
   ```bash
   git clone git@github.com:SanketParab3004/Telegram-OSInt.git
   cd Telegram-OSInt
   ```

2. Open the repository in your preferred code editor (e.g., VSCode, PyCharm).

---

#### **Setting Up Python Environment**  

1. **Install Python (Recommended: 3.10)**:  
   Ensure compatibility by using Python 3.10 to avoid library issues. Check your Python version:  
   ```bash
   python --version
   ```

2. **Create and Activate Virtual Environment**:  
   ```bash
   python -m venv venv
   # Activate the virtual environment:
   source venv/bin/activate   # Linux/Mac
   .\venv\Scripts\activate    # Windows
   ```

3. **Install Required Dependencies**:  
   ```bash
   pip install -r requirements.txt
   ```

---

#### **Configure `configs.py`**  

1. **Create `configs.py`** in the root directory:  
   ```python
   # Basic configurations (Replace `None` with your details)
   PHONE_NUMBER: str = None
   API_HASH: str = None
   API_ID: int = None

   # Optional: Proxy configurations
   PROXIES: list[dict] = [
       {
           "proxy_type": "socks5",
           "addr": "123.123.123.123",
           "port": 1080,
           "username": "user",
           "password": "pass",
           "rdns": True,
       }
   ]

   # Elasticsearch configurations
   es_username: str = "elastic"
   es_password: str = "password"
   es_ca_cert_path: str = "/path/to/http_ca.crt"
   ```

   > Replace placeholder values with your **[Telegram API](https://my.telegram.org/) credentials** and **proxy settings**.

---

#### **Telegram API Setup**  

1. Visit [Telegram API](https://my.telegram.org/).  
2. Log in with your Telegram account.  
3. Navigate to **API Development Tools** and create a new application.  
4. Save the `API_ID` and `API_HASH` for use in `configs.py`.

---

#### **Running the Project**  

1. **Scraping Telegram Data**:  
   ```bash
   python scrape.py --get-entities --throttle-time 10 20
   ```

2. **Exporting Data to Elasticsearch** (optional):  
   Ensure [Elasticsearch](https://www.elastic.co/downloads/elasticsearch) is running locally.  
   ```bash
   python scrape.py --export-to-es
   ```

3. **Debugging**:  
   Enable detailed logs for troubleshooting:  
   ```bash
   python scrape.py --debug
   ```

---

#### **Optional: Setting Up Elasticsearch & [Kibana](https://www.elastic.co/downloads/kibana)**  

1. Install Elasticsearch and Kibana:  
   - [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)  
   - [Kibana](https://www.elastic.co/downloads/kibana)

2. Start Elasticsearch:  
   ```bash
   ./bin/elasticsearch
   ```

3. Start Kibana:  
   ```bash
   ./bin/kibana
   ```

4. Update `configs.py` with Elasticsearch credentials and CA certificate path.

5. View your indexed data in Kibana by navigating to `http://localhost:5601`.

---

#### **Proxies Configuration (Optional)**  

Use SOCKS5 proxies for anonymity. Set up proxy servers via **DigitalOcean** or similar platforms. Add proxy details to `configs.py`.

---

#### **First Execution**  

- Launch the master script (`run_OSInt.py`) to orchestrate the data scraping and analysis pipeline.  
  ```bash
  python run_OSInt.py
  ```

---

This completes the development environment setup for the **Telegram OSINT for Cyber Threat Intelligence Analysis** project. For further assistance, refer to the [[Advanced Integration](https://chatgpt.com/c/67479a5f-9f68-800d-bde4-5e0531e5729f#)](#) page.