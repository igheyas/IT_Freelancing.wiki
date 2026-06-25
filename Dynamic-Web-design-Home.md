[Back](https://github.com/igheyas/IT_Freelancing/wiki)

<img width="1688" height="688" alt="image" src="https://github.com/user-attachments/assets/708ce4a7-4199-4279-b062-738d369a8115" />
https://stackblitz.com/
click to sign in with google

<img width="2868" height="1316" alt="image" src="https://github.com/user-attachments/assets/bed5b2a2-98d2-434a-ab77-2a64b326d178" />
<img width="1616" height="638" alt="image" src="https://github.com/user-attachments/assets/5886c45b-3476-4d8a-b70e-db79e6e42745" />
<img width="1127" height="1104" alt="image" src="https://github.com/user-attachments/assets/e97eb5a0-e06d-4f5c-836c-f9ef0de8fbc3" />
<img width="2776" height="1608" alt="image" src="https://github.com/user-attachments/assets/d6535fc1-cbfa-4e33-957c-8f6aabeb56bd" />
<img width="1546" height="446" alt="image" src="https://github.com/user-attachments/assets/c0b91f91-cd19-429c-8a20-8e33a0517f33" />
<img width="2200" height="942" alt="image" src="https://github.com/user-attachments/assets/c7b644d9-d9c2-4903-8003-6ec35c1552ff" />
<img width="2646" height="1388" alt="image" src="https://github.com/user-attachments/assets/fd5f848d-3779-4c30-9173-a1c2b42c6d77" />

<img width="1528" height="478" alt="image" src="https://github.com/user-attachments/assets/2e0fd66a-8b69-42f9-99b0-cb2c56e43527" />
<img width="2846" height="1598" alt="image" src="https://github.com/user-attachments/assets/b339ec6b-8b53-4839-baa7-fffa8b03c8f6" />
<img width="1608" height="812" alt="image" src="https://github.com/user-attachments/assets/f8e5e955-1048-456e-aa37-43646bb5f8c2" />

```python
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Dynamic Lead Form</title>
  <style>
    body { font-family: system-ui, sans-serif; margin: 40px; background: #f0f4f8; }
    .card { background: white; padding: 25px; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.05); max-width: 360px; }
    input { width: 100%; padding: 10px; margin: 10px 0; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
    #status { font-weight: bold; font-size: 14px; margin-top: 5px; }
  </style>
</head>
<body>

<div class="card">
  <h3>Join Our Business Portal</h3>
  <label for="email">Enter your corporate email address:</label>
  <input type="email" id="email" placeholder="you@company.com">
  <div id="status"></div>
</div>

<script src="script.js"></script>
</body>
</html>

```
<img width="1550" height="380" alt="image" src="https://github.com/user-attachments/assets/6822ae57-e2d9-46b0-a643-f46244b01fe7" />
<img width="1554" height="1294" alt="image" src="https://github.com/user-attachments/assets/fe6a5bb7-95bb-4511-b0f1-12a6e2713c09" />

<img width="1960" height="1312" alt="image" src="https://github.com/user-attachments/assets/d017d381-cf43-43be-8125-66891d90154e" />

```python
document.getElementById('email').addEventListener('input', function(e) {
  let email = e.target.value;
  let statusDiv = document.getElementById('status');

  if (email.length < 5) {
    statusDiv.innerText = "";
    return;
  }

  // Simulate our backend business rules running instantly
  let bannedDomains = ['gmail.com', 'yahoo.com', 'hotmail.com', 'outlook.com'];
  let domain = email.split('@')[1] ? email.split('@')[1].toLowerCase() : '';

  if (bannedDomains.includes(domain)) {
    statusDiv.style.color = 'red';
    statusDiv.innerText = '❌ Personal generic accounts not allowed. Corporate domains only!';
  } else if (domain.includes('.')) {
    statusDiv.style.color = 'green';
    statusDiv.innerText = '✅ Corporate email verified! Proceed to sign up.';
  } else {
    statusDiv.style.color = 'orange';
    statusDiv.innerText = '✍️ Typing email domain...';
  }
});

```
<img width="1592" height="538" alt="image" src="https://github.com/user-attachments/assets/c0c1532a-5742-4ba7-b2a9-76a89e92461c" />
<img width="2868" height="1604" alt="image" src="https://github.com/user-attachments/assets/794a817d-215e-4739-b62b-a47f5f77fac5" />
<img width="1776" height="1232" alt="image" src="https://github.com/user-attachments/assets/31071f5a-5982-44db-b3fd-c4139e113b4d" />
<img width="2862" height="1630" alt="image" src="https://github.com/user-attachments/assets/cde1ea57-9edd-40f1-b881-997d17cbeaf9" />
<img width="1786" height="956" alt="image" src="https://github.com/user-attachments/assets/e05172f6-92b4-49f3-9320-bbcf8901f254" />
<img width="1934" height="1446" alt="image" src="https://github.com/user-attachments/assets/747cac6a-ed59-476b-95aa-42f03d1afd02" />
<img width="1676" height="1214" alt="image" src="https://github.com/user-attachments/assets/967120a2-6d24-4d86-ab2a-c8002a7b928d" />
