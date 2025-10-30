perintah untuk menjalankan samba
sudo systemctl enable smb --now
sudo systemctl enable nmb --now

membuat directory untuk menjadi tempat berbagi file
mkdir -p /home/user/share

melakukan pemberian izin terhadap folder tersebut
chmod 777 /home/user/share

anda bisa memastikan directory/folder tersebut telah ada
ls /home/user

memberi aturan pada samba
sudo nano /etc/samba/samba.conf

setelah memberi aturan anda perlu melakukan restart terhadap samba
sudo systemctl restart smb nmb

berikan izin terhadap firewall untuk samba
sudo firewall-cmd --permanent --add-service=samba

lakukan reload terhadap firewall
sudo firewall-cmd --reload

membuat user terhadap server
sudo passwd -a nama

tampilkan user
sudo pdbl -L

