# ✅ Windows 10-friendly step-by-step setup for Free Claude Code Router with Gemini

**Step 1: Install the tools**

1. Open PowerShell (Run as Administrator) and run:

```python

npm install -g @anthropic-ai/claude-code @musistudio/claude-code-router

```

**✅ This installs both Claude CLI and Claude Code Router globally.**

**Step 2: Create configuration directories**

2. Still in PowerShell, run these commands one by one:

```python

mkdir "$env:USERPROFILE\.claude-code-router"
mkdir "$env:USERPROFILE\.claude"

```

**Step 3: Create the router config file**

3. In PowerShell, run:

```python
@"
{
  "LOG": true,
  "LOG_LEVEL": "info",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "API_TIMEOUT_MS": 600000,
  "Providers": [
    {
      "name": "gemini",
      "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
      "api_key": "$env:GOOGLE_API_KEY",
      "models": [
        "gemini-2.5-flash",
        "gemini-2.0-flash"
      ],
      "transformer": {
        "use": ["gemini"]
      }
    }
  ],
  "Router": {
    "default": "gemini,gemini-2.5-flash",
    "background": "gemini,gemini-2.5-flash",
    "think": "gemini,gemini-2.5-flash",
    "longContext": "gemini,gemini-2.5-flash",
    "longContextThreshold": 60000
  }
}
"@ | Out-File -Encoding utf8 "$env:USERPROFILE\.claude-code-router\config.json"
```
## ✅ This creates config.json inside your .claude-code-router folder.


**Step 4: Set your Google API Key**

Replace **YOUR_KEY_HERE** with your actual Gemini API key.

```python
[System.Environment]::SetEnvironmentVariable('GOOGLE_API_KEY', 'YOUR_KEY_HERE', 'User')
```

**Important:**
- you can also add api_key in config.json file hardcoded by opening it manually in vs code.
- Close all PowerShell windows and reopen them for the key to take effect.


# Step 5: Check the versions installed

- Open your CMD
-Run these commands one by one: 
```python

ccr version 
#claude-code-router version: 1.0.71
claude --version
#output:  2.0.55 (Claude Code)
echo %GOOGLE_API_KEY%
#output: It will show your actual api key

```

# Step 6: Daily Workflow
Open two terminals separately:

- **Terminal 1 - Start router FIRST**
```python
ccr start
# Wait for: ✅ Service started successfully
```

- **Terminal 2 - THEN use Claude (after router is ready)**
```python
cd ~/your-project

# Use
ccr code
```

![claude](./claude.jpg) 



