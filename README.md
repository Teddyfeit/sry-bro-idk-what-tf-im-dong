# Tutorial: Send a Popup Message to a Friend’s PC (Windows Batch)

## Before you start
- Works on Windows PCs on the same network (like a school PC room).
- You need your friend’s permission.
- School PCs are often locked down. The **remote popup** may be blocked by policy/firewall or require permissions. If it is blocked, use the **local popup** method at the end.

---

## Step 1: Find your friend’s computer name
Do this on **your friend’s computer**:

1. Press **Win + R**.
2. Type `cmd` and press **Enter**.
3. In the black window, type:
   ```bat
   hostname
   ```
4. Press **Enter**. The text shown (for example `LAB-PC-07`) is the computer name. Write it down.

**Other ways to find it:**
- In Command Prompt, type: `echo %COMPUTERNAME%`
- Look for a sticker on the PC/monitor (school labs often label them).

**Optional (if you know their IP):** on your PC run `ping -a THEIR_IP`. You can get their IP on their PC with `ipconfig` (look for “IPv4 Address”).

---

## Step 2: Create the batch program
Do this on **your computer**:

1. Open **Notepad**.
2. Paste this code:

   ```bat
   @echo off
   title Popup Sender
   set /p PC=Friend computer name: 
   set /p TEXT=Message to send: 

   msg * /server:%PC% "%TEXT%"

   if errorlevel 1 (
       echo.
       echo Message failed. The msg command may be disabled or you may not have permission.
   ) else (
       echo.
       echo Message sent.
   )
   pause
   ```

3. Click **File > Save As...**
4. Set **Save as type** to **All Files (*.*)**.
5. Name it `sendpopup.bat` and save it (e.g., Desktop or USB drive).

> Important: Make sure the file ends with `.bat`, not `.bat.txt`.

---

## Step 3: Run it
1. Double-click `sendpopup.bat`.
2. When asked, type your friend’s **computer name** (from Step 1) and press **Enter**.
3. Type your message and press **Enter**.
4. If it works, a popup will appear on your friend’s screen.

---

## If it doesn’t work (common on school PCs)
The `msg` command is often disabled on school networks. In that case, you can’t reliably send a remote popup.

### Local popup alternative (runs on the PC where you want the popup)
This shows a popup on the computer it is run on:

1. Open Notepad on that PC.
2. Paste this:

   ```bat
   @echo off
   mshta "javascript:alert('Hi! This is a test message.');close()"
   ```

3. Save as `popup.bat` (**All Files**).
4. Double-click it to show the popup.

To change the message, edit the text between the quotes: `alert('Your message here')`.

---

## Troubleshooting / notes
- **“Error 5” or access denied:** You don’t have permission to message that PC.
- **“Error 1722” / not found:** The computer name is wrong, or the PC isn’t reachable on the network.
- **`msg` not recognized/disabled:** Use the local popup method instead.
- **`net send` doesn’t work:** It was removed from modern Windows.
- Only use this with friends who agree to it. Unsolicited popups can break school rules.


You can’t reliably get *every* PC’s hostname remotely on a locked-down school network, but you can try these from your own PC (no admin). Results depend on what the network allows.

## 1. List computers your PC can see
```bat
net view
```
If it works, it will show computer names. If it’s empty or says access denied, discovery is blocked.

## 2. Find names from IP addresses your PC knows
```bat
arp -a
```
This lists IPs. For any IP that might be your friend’s, try:
```bat
ping -a 192.168.x.x
```
(Replace with the IP.) Sometimes this shows the hostname. You can also try:
```bat
nbtstat -A 192.168.x.x
```

## 3. Best option if your friend is nearby
Ask your friend to run this on their PC and tell you the result (you don’t have to go to it if they can read it to you):
```bat
hostname
```
Or to get their IP (which you can then resolve with `ping -a`):
```bat
ipconfig
```
(Look for the IPv4 address.)

## Note
- There’s usually no way to list *all* hostnames on a restricted school network without admin/IT access.
- Even if you get the right name, `msg` may still be blocked by school policy. In that case, the local popup script has to be run on your friend’s PC.
