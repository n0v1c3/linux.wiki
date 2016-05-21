#mail
- [Install guide](mailutils#install-guide)
 - [Arch install](mailutils#arch-install)
 - [Ubuntu install](mailutils#ubuntu-install)

##Install guide

###Arch install
**Incomplete**

###Ubuntu install
```bash
sudo apt-get install mailutils
```
No configuration

```bash
sudo apt-get install ssmtp
sudo vim /etc/ssmtp/ssmtp.conf
```
Add the following to the end of the file see. For more information regarding <google app pass> see [[Google Application Password|Google App Pass]].
```bash
AuthUser=<user>@gmail.com
AuthPass=<google app pass>
mailhub=smtp.gmail.com:587
UseSTARTTLS=YES
```