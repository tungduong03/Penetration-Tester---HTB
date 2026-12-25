# lab 

Câu hỏi 1 và 2 gợi ý có tài khoản trong directory user 

ta tìm thấy trong file 

```bash
www-data@inlanefreight.local:/home/webadmin# cat for-admin-eyes-only
# note to self,
in order to reach server01 or other servers in the subnet from here you have to us the user account:mlefay
with a password of :
Plain Human work!
```

`mlefay:Plain Human work!`

Copy file id_rsa về máy, kết nối ssh đến 10.129.229.129

```bash
─[eu-academy-3]─[10.10.14.189]─[htb-ac-1384230@htb-qjjkkqqbff]─[~]
└──╼ [★]$ nano id_rsa
┌─[eu-academy-3]─[10.10.14.189]─[htb-ac-1384230@htb-qjjkkqqbff]─[~]
└──╼ [★]$ chmod 600 id_rsa
┌─[eu-academy-3]─[10.10.14.189]─[htb-ac-1384230@htb-qjjkkqqbff]─[~]
└──╼ [★]$ ssh -i id_rsa webadmin@10.129.229.129
Welcome to Ubuntu 20.04.4 LTS (GNU/Linux 5.4.0-109-generic x86_64)

 * Documentation:  https://help.ubuntu.com
```

Tìm host mở 

```bash
webadmin@inlanefreight:~$ for i in {1..254};do (ping -c 1 172.16.5.$i | grep "bytes from" &); done
64 bytes from 172.16.5.15: icmp_seq=1 ttl=64 time=0.021 ms
64 bytes from 172.16.5.35: icmp_seq=1 ttl=128 time=2.75 ms
webadmin@inlanefreight:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: ens160: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether a2:de:ad:f2:0e:c4 brd ff:ff:ff:ff:ff:ff
    inet 10.129.229.129/16 brd 10.129.255.255 scope global dynamic ens160
       valid_lft 2289sec preferred_lft 2289sec
    inet6 dead:beef::a0de:adff:fef2:ec4/64 scope global dynamic mngtmpaddr 
       valid_lft 86396sec preferred_lft 14396sec
    inet6 fe80::a0de:adff:fef2:ec4/64 scope link 
       valid_lft forever preferred_lft forever
3: ens192: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether a2:de:ad:01:1a:cb brd ff:ff:ff:ff:ff:ff
    inet 172.16.5.15/16 brd 172.16.255.255 scope global ens192
       valid_lft forever preferred_lft forever
    inet6 fe80::a0de:adff:fe01:1acb/64 scope link 
       valid_lft forever preferred_lft forever
```

Vậy host mở là 172.16.5.35

