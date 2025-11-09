# SIH-AI--driven-Chatbot
## Name:Mohanaprabha S
## Reg:212224040197
## Aim:
To create a demo web page for an Intelligent Enterprise Assistant that allows users to log in with email OTP, upload documents, and ask questions to get AI-generated answers.

## Procedure:
1.Design a web page using HTML and CSS for layout and styling.

2.Add a login section to verify users through email OTP (2FA).

3.After login, allow users to upload PDF or TXT documents.

4.Add a text area for users to ask questions related to uploaded documents.

5.Use JavaScript to send and receive data from backend API endpoints:

/start_2fa for sending OTP

/verify_2fa for verifying OTP

/upload_document for uploading files

/chat for question answering

6.Display the AI answer and source details on the same page.

## Program:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Intelligent Enterprise Assistant</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f4f8;
      margin: 0;
      padding: 20px;
    }
    .container {
      max-width: 600px;
      background: #fff;
      margin: auto;
      border-radius: 10px;
      padding: 20px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    h2 { text-align: center; }
    label { display: block; margin-top: 10px; font-weight: bold; }
    input, textarea, select {
      width: 100%;
      padding: 8px;
      margin-top: 4px;
      border: 1px solid #ccc;
      border-radius: 6px;
    }
    button {
      background: #007bff;
      color: #fff;
      border: none;
      padding: 10px 15px;
      border-radius: 6px;
      margin-top: 10px;
      cursor: pointer;
    }
    button:hover { background: #0056b3; }
    .output {
      margin-top: 10px;
      background: #f9fafc;
      border: 1px solid #ddd;
      border-radius: 6px;
      padding: 10px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>Intelligent Enterprise Assistant</h2>
    <h3>1. Login with Email OTP</h3>
    <label>Email:</label>
    <input type="email" id="email" placeholder="you@company.com">
    <button id="sendOtp">Send OTP</button>
    <div id="otpSection" style="display:none;">
      <label>Enter OTP:</label>
      <input type="text" id="otp" placeholder="123456">
      <button id="verifyOtp">Verify</button>
    </div>
    <div id="loginStatus" class="output">Not logged in</div>
    <h3>2. Upload Document</h3>
    <input type="file" id="fileInput" accept=".pdf,.txt">
    <button id="uploadBtn" disabled>Upload</button>
    <div id="uploadStatus" class="output">No file uploaded.</div>
    <h3>3. Ask a Question</h3>
    <textarea id="question" rows="3" placeholder="Ask your question here"></textarea>
    <select id="topk">
      <option value="3">Top 3</option>
      <option value="1">Top 1</option>
      <option value="5">Top 5</option>
    </select>
    <button id="askBtn" disabled>Ask</button>
    <div id="answer" class="output">No answer yet.</div>
  </div>
  <script>
    const API_BASE = 'http://localhost:8000';
    let sessionToken = null;
    let currentEmail = null;

    document.getElementById('sendOtp').onclick = async () => {
      const email = document.getElementById('email').value.trim();
      if (!email) return alert("Enter your email");
      const res = await fetch(API_BASE + '/start_2fa', {
        method: 'POST', headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({email})
      });
      if (res.ok) {
        alert("OTP sent to your email!");
        document.getElementById('otpSection').style.display = 'block';
        currentEmail = email;
      } else {
        alert("Failed to send OTP");
      }
    };

    document.getElementById('verifyOtp').onclick = async () => {
      const otp = document.getElementById('otp').value.trim();
      if (!otp) return alert("Enter OTP");
      const res = await fetch(API_BASE + '/verify_2fa', {
        method: 'POST', headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({email: currentEmail, otp})
      });
      const data = await res.json();
      if (res.ok) {
        sessionToken = data.token;
        document.getElementById('loginStatus').textContent = "Login successful!";
        document.getElementById('uploadBtn').disabled = false;
        document.getElementById('askBtn').disabled = false;
      } else {
        alert("Invalid OTP");
      }
    };

    document.getElementById('uploadBtn').onclick = async () => {
      const f = document.getElementById('fileInput').files[0];
      if (!f) return alert("Select a file first");
      const fd = new FormData();
      fd.append('email', currentEmail);
      fd.append('token', sessionToken);
      fd.append('file', f);
      const res = await fetch(API_BASE + '/upload_document', {method:'POST', body: fd});
      const data = await res.json();
      if (res.ok) {
        document.getElementById('uploadStatus').textContent = "Uploaded successfully!";
      } else {
        alert("Upload failed: " + (data.detail || 'error'));
      }
    };

    document.getElementById('askBtn').onclick = async () => {
      const q = document.getElementById('question').value.trim();
      if (!q) return alert("Enter a question");
      const topk = Number(document.getElementById('topk').value);
      const res = await fetch(API_BASE + '/chat?token=' + encodeURIComponent(sessionToken), {
        method: 'POST', headers: {'Content-Type':'application/json'},
        body: JSON.stringify({email: currentEmail, query: q, top_k: topk})
      });
      const data = await res.json();
      if (res.ok) {
        document.getElementById('answer').textContent = data.answer || "No answer found.";
      } else {
        document.getElementById('answer').textContent = "Error: " + (data.detail || 'Failed');
      }
    };
  </script>
</body>
</html>
```


## Output:

<img width="1919" height="1133" alt="image" src="https://github.com/user-attachments/assets/4d0a03a9-3554-4417-9c3b-89f7e5b169bd" />


## Result:
A simple demo webpage was created where the user can log in with OTP, upload documents, and ask questions to get answers from the uploaded files.
