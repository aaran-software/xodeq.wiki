<html>
<body>
<!--StartFragment--><h3 data-pm-slice="0 0 []">✅ Common Fixes for Gmail SMTP Issues</h3><h4>🔐 1. <strong>Enable 2-Step Verification &amp; Use App Passwords</strong></h4><p>Since <strong>May 30, 2022</strong>, Google <strong>no longer allows less secure apps</strong> to use your Gmail username and password for SMTP. Instead:</p><ul data-tight="true"><li><p>Go to <a class="ring-ui-link_f850" href="https://myaccount.google.com/security" _shouldbeunfurled="false" target="_blank" rel="noopener noreferrer nofollow">https://myaccount.google.com/security</a></p></li><li><p>Enable <strong>2-Step Verification</strong></p></li><li><p>After that, go to: <a class="ring-ui-link_f850" href="https://myaccount.google.com/apppasswords" _shouldbeunfurled="false" target="_blank" rel="noopener noreferrer nofollow">https://myaccount.google.com/apppasswords</a></p></li><li><p>Select <strong>App = Mail</strong>, and <strong>Device = Other (e.g. Frappe/ERP)</strong></p></li><li><p>Google will generate a <strong>16-character App Password</strong> — copy it.</p></li></ul><p>🔁 Use <strong>this app password</strong> in Frappe email account settings instead of your regular Gmail password.</p><div><hr></div><h4>⚙️ 2. <strong>Correct SMTP Settings for Gmail</strong></h4><p>Make sure your Frappe Email Account settings use:</p>
Setting | Value
-- | --
Email ID | youraddress@gmail.com
SMTP Server | smtp.gmail.com
SMTP Port | 587
Use TLS | ✅ (Yes)
Login ID | youraddress@gmail.com
Password | ⚠️ Use the App Password, not your Gmail password

<div><hr></div><h4>🧪 3. <strong>Test SMTP Manually (optional, via terminal)</strong></h4><p>To confirm the issue is not Frappe, you can try:</p><pre data-params="bash"><code>python3
&gt;&gt;&gt; import smtplib
&gt;&gt;&gt; smtp = smtplib.SMTP("smtp.gmail.com", 587)
&gt;&gt;&gt; smtp.starttls()
&gt;&gt;&gt; smtp.login("youraddress@gmail.com", "your-app-password")</code></pre><p>If that works, the credentials are correct and issue is within Frappe's config.</p><div><hr></div><h3>✅ Summary</h3><ul data-tight="true"><li><p>Don't use your Gmail password directly.</p></li><li><p>Use <strong>App Passwords</strong> with 2-Step Verification.</p></li><li><p>Double-check SMTP config in Frappe.</p></li><li><p>Gmail is strict now — regular login won't work.</p></li></ul><p><img src="https://aaran.youtrack.cloud/api/files/386-0?sign=MTc1NTA0MzIwMDAwMHwyLTF8Mzg2LTB8Zl9MZDBkMzRTbmRkTGhtUU5uS3pEM1FScnlOYjNub1doekJQUncxOVphSQ0K&amp;updated=1754804406211" data-attach-name="image.png"><br><img src="https://aaran.youtrack.cloud/api/files/386-1?sign=MTc1NTA0MzIwMDAwMHwyLTF8Mzg2LTF8aGh4YmIxSjIyamYxek5BaklEUEFxRWVyMmRjc0lvRWloZVNxLWFDUHl5bw0K&amp;updated=1754804406211" data-attach-name="image1.png"></p><!--EndFragment-->
</body>
</html>