```
$ ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/data/data/com.termux/files/home/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /data/data/com.termux/files/home/.ssh/id_rsa
Your public key has been saved in /data/data/com.termux/files/home/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:R0NiIgah/Mgm/tR7WqdMhL7GX0ASasc0Fm441LH1ZsI u0_a177@localhost
The key's randomart image is:
+---[RSA 3072]----+
|  o++B+.o .      |
|....Bo*o.o       |
|.. = B E +o      |
|. + + + +. .     |
|.+ . . oS .      |
|+   o . ..       |
| . ..o o o       |
|  o  o*.+        |
|   ..+++         |
+----[SHA256]-----+
$ ssh-copy-id -i ~/.ssh/id_rsa.pub pi@192.168.1.56
/data/data/com.termux/files/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/data/data/com.termux/files/home/.ssh/id_rsa.pub"
/data/data/com.termux/files/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/data/data/com.termux/files/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
pi@192.168.1.56's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'pi@192.168.1.56'"
and check to make sure that only the key(s) you wanted were added.

$ ssh pi@192.168.1.56
Linux takamine-pi 5.4.83-v7l+ #1379 SMP Mon Dec 14 13:11:54 GMT 2020 armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Mon Jan 18 23:41:54 2021 from 192.168.1.33
pi@takamine-pi:~ $ ls
aws.tgz    Documents  pi@192.168.1.48                     Templates
Bookshelf  Downloads  Public                              Videos
Desktop    Music      temperature-2020-12-22-19-37-56.py  Workspaces
pi@takamine-pi:~ $ exit
logout
Connection to 192.168.1.56 closed.
$ ls
aws.tgz
$ ls
aws.tgz
$ cd .aws
bash: cd: .aws: No such file or directory
$ tar.
No command tar. found, did you mean:
 Command tar in package tar
$
$
$ tar -xvzf aws.tgz
.aws/
.aws/aws_info/
.aws/aws_info/aws.tar
.aws/aws_info/aws/
.aws/aws_info/aws/jeff_account
.aws/aws_info/aws/mslice
.aws/aws_info/aws/sns_info
.aws/aws_info/aws/cloudfrontkey.pem
.aws/aws_info/aws/project12
.aws/._minecraft-server-3.pem
.aws/lovenancytorres.ip
.aws/._jtorres_397P-GS8.pem
.aws/jtorres_397P-GS6.pem
.aws/minecraft-ec2-C.pem
.aws/minecraft-server-4.ip
.aws/._mompy-dev-jt.pem
.aws/minecraft-server-3.ip
.aws/jtorres_web.pem
.aws/minecraft-server-3.pem
.aws/jtorres_397P.ip
.aws/jtorres_397P-GS5.pem
.aws/onsight-landlords-keypair.tgz
.aws/jtorres_web.ip
.aws/._LightsailDefaultKey-us-west-2.pem
.aws/jtorres_397P-GS8.ip
.aws/LightsailDefaultKey-us-west-2.pem
.aws/ssh-ec2
.aws/jtorres_397P-GS8.pem
.aws/m2020-jtorres-keypair.pem
.aws/minecraft-server-4.pem
.aws/mompy-dev-jt.pem
.aws/jtorres_397P-GS6.ip
.aws/LightsailDefaultKey-us-west-2.ip
.aws/._minecraft-ec2-C.pem
.aws/.aws/
.aws/.aws/jtorres_397P-GS4.ip
.aws/.aws/._ec2-user@18.216.201.135
.aws/.aws/PussInBoots.pem
.aws/.aws/PussInBoots.ip
.aws/.aws/jaytorres_com.pem
.aws/.aws/jtorres_397P-GS5.pem
.aws/.aws/._jaytorres_com.pem
.aws/.aws/._jtorres_397P-GS4.pem
.aws/.aws/jaytorres_com.ip
.aws/.aws/jtorres_397P-GS3.pem
.aws/.aws/jtorres_397P-GS3.ip
.aws/.aws/._jtorres_397P-GS3.pem
.aws/.aws/jtorres_397P-GS5.ip
.aws/.aws/jtorres_397P-GS4.pem
.aws/.aws/._PussInBoots.pem
.aws/.aws/ec2-user@18.216.201.135
.aws/.aws/._jtorres_397P-GS2.pem
.aws/.aws/._jtorres_397P-GS5.pem
.aws/.aws/jtorres_397P-GS2.pem
.aws/jtorres_397P-GS3.pem
.aws/jtorres_397P-GS3.ip
.aws/credentials
.aws/thisisfine.wine.ip
.aws/._m2020-jtorres-keypair.pem
.aws/onsight-landlords-keypair.ip
.aws/jtorres_397P.pem
.aws/jtorres_397P-GS5.ip
.aws/aws.tgz
.aws/mompy-dev-jt.ip
.aws/._onsight-landlords-keypair.pem
.aws/tmp/
.aws/tmp/11387_logs.zip
.aws/tmp/rpm_qa_output.log
.aws/tmp/lsof_Pni_output.log
.aws/tmp/chkconfig_list_output.log
.aws/tmp/11387_logs.tgz
.aws/tmp/ps_ef_output.log
.aws/minecraft-ec2-C.ip
.aws/README.md
.aws/onsight-landlords-keypair.pem
.aws/._minecraft-server-4.pem
$ cd .aws
$ ls
LightsailDefaultKey-us-west-2.ip   jtorres_web.pem
LightsailDefaultKey-us-west-2.pem  lovenancytorres.ip
README.md                          m2020-jtorres-keypair.pem
aws.tgz                            minecraft-ec2-C.ip
aws_info                           minecraft-ec2-C.pem
credentials                        minecraft-server-3.ip
jtorres_397P-GS3.ip                minecraft-server-3.pem
jtorres_397P-GS3.pem               minecraft-server-4.ip
jtorres_397P-GS5.ip                minecraft-server-4.pem
jtorres_397P-GS5.pem               mompy-dev-jt.ip
jtorres_397P-GS6.ip                mompy-dev-jt.pem
jtorres_397P-GS6.pem               onsight-landlords-keypair.ip
jtorres_397P-GS8.ip                onsight-landlords-keypair.pem
jtorres_397P-GS8.pem               onsight-landlords-keypair.tgz
jtorres_397P.ip                    ssh-ec2
jtorres_397P.pem                   thisisfine.wine.ip
jtorres_web.ip                     tmp
$ cd
$ cd .ssh
$ ls
authorized_keys  id_rsa  id_rsa.pub  known_hosts
$ ls
authorized_keys  id_rsa  id_rsa.pub  known_hosts
$ which oython
$ python --version
Python 3.9.1
$ pip install virtualenv
Collecting virtualenv
  Downloading virtualenv-20.3.1-py2.py3-none-any.whl (5.7 MB)
     |████████████████████████████████| 5.7 MB 1.2 MB/s
Collecting appdirs<2,>=1.4.3
  Downloading appdirs-1.4.4-py2.py3-none-any.whl (9.6 kB)
Collecting filelock<4,>=3.0.0
  Downloading filelock-3.0.12-py3-none-any.whl (7.6 kB)
Collecting six<2,>=1.9.0
  Downloading six-1.15.0-py2.py3-none-any.whl (10 kB)
Collecting distlib<1,>=0.3.1
  Downloading distlib-0.3.1-py2.py3-none-any.whl (335 kB)
     |████████████████████████████████| 335 kB 2.7 MB/s
Installing collected packages: appdirs, filelock, six, distlib, virtualenv
Successfully installed appdirs-1.4.4 distlib-0.3.1 filelock-3.0.12 six-1.15.0 virtualenv-20.3.1
WARNING: You are using pip version 20.2.3; however, version 20.3.3 is available.
You should consider upgrading via the '/data/data/com.termux/files/usr/bin/python3 -m pip install --upgrade pip' command.
$ python3 -m pip install --upgrade pip
Collecting pip
  Downloading pip-20.3.3-py2.py3-none-any.whl (1.5 MB)
     |████████████████████████████████| 1.5 MB 2.1 MB/s
Installing collected packages: pip
  Attempting uninstall: pip
    Found existing installation: pip 20.2.3
    Uninstalling pip-20.2.3:
      Successfully uninstalled pip-20.2.3
```