#### **Why is this change necessary?**
Recently, we’ve encountered issues with `yt-dlp` failing to download videos from YouTube due to frequent updates and restrictions by YouTube. To ensure smooth operations, we’ve implemented an alternative solution using a Python script powered by `pytube`.

This change requires you to update your encoder and ensure that both Python and `pytube` are installed on your server.

---

#### **Steps to Update Your Encoder**
1. **Pull the Latest Changes**:
   Make sure your encoder is updated with the latest changes from the repository:
   ```bash
   cd /path/to/your/encoder
   sudo git pull 
   ```

2. **Verify Your Encoder Configuration**:
   Ensure that your encoder is correctly configured to use the new Python script. If you encounter issues, check the logs for any errors and consult this guide.

---

#### **Install Python and Pytube on Ubuntu**
You need Python (version 3.x) and the `pytube` library installed on your server. Follow the steps below:

1. **Update your package lists**:
   ```bash
   sudo apt update
   ```

2. **Install Python 3 and Pip**:
   ```bash
   sudo apt install -y python3 python3-pip
   ```

3. **Verify Python Installation**:
   ```bash
   python3 --version
   ```
   You should see an output like `Python 3.x.x`.

4. **Install Pytube**:
   ```bash
   python3 -m pip install pytube
   ```

5. **Verify Pytube Installation**:
   Run the following command to ensure `pytube` is installed:
   ```bash
   python3 -m pip show pytube
   ```
   If installed, it will display details about the `pytube` package.
