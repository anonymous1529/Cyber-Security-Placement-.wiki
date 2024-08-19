# L3mon
L3MON - Remote Android Managment Suite Kali LInux, Ubuntu by EFX Tv .

Step 1 : Download the tool using this https://github.com/efxtv/L3MON.git

Step 2: Check this are installed Prerequisites
Java Runtime Environment 8
NodeJs
A Server

Step 3 :install PM2
    npm install pm2 -g
    npm install
    npm audit fix
    npm audit
![image](https://github.com/user-attachments/assets/61ef2625-f0f0-4f38-9429-38915821b8c1)

Step 4 :Set a Username & Password

    Stop L3MON pm2 stop index
    Open maindb.json in a text editor
    MD5 Hash echo -n efxtv | openssl md5|awk '{print $2}'
    under admin
        set the username as plain text
        set the password as a LOWERCASE MD5 hash
![image](https://github.com/user-attachments/assets/002c503d-e0f3-4a90-877e-ab2f68ca5050)
save the file.

Step 5: pm2 restart all.
![image](https://github.com/user-attachments/assets/ac67cd48-bd5d-4ebc-860f-8732d99a5561)
Step 6: Go to browser and search http://127.0.0.1:22533.Login that you see the dashboard.
![image](https://github.com/user-attachments/assets/5807fb53-d251-4672-bdbd-92b7126a002b)

Step 7:And Give your ip address and build the apk.
![image](https://github.com/user-attachments/assets/ab8422a9-f3d7-403c-a242-e84c9e4d4f06)





