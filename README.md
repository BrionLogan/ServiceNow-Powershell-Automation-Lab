# ServiceNow PowerShell Automation Lab 🚀

I built this lab to learn how to automate repetitive ticket creation rather than manually creating incidents for common support issues.

Using PowerShell, I connected to the ServiceNow Table API and automatically created an incident through a REST API call.

## ⚙️ What it does

- Connects to a ServiceNow developer instance  
- Authenticates using Base64 encoded credentials  
- Builds a JSON payload with incident details  
- Sends a POST request to ServiceNow  
- Automatically creates an incident ticket  

## 🛠️ Technologies Used

- PowerShell  
- ServiceNow  
- REST API  
- JSON  
- Base64 Authentication  

## 💻 Script

```powershell
$body = @{
    short_description = "VPN access issue - automated ticket"
    description = "User unable to connect to corporate VPN. Ticket created through PowerShell automation."
    category = "network"
    impact = "2"
    urgency = "2"
} | ConvertTo-Json
```

The script performs:

- Authentication setup  
- JSON payload creation  
- API request submission  
- Incident creation verification  

## ✅ Results

The script successfully created an incident in ServiceNow via automation rather than manual ticket entry.

---

## 📸 ServiceNow Incident Created

<img width="1712" height="884" alt="image" src="https://github.com/user-attachments/assets/ceae9ba9-a670-42cb-a759-1775c03c9881" />
