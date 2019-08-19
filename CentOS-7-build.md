# Building the rust code
* OS info
```
[me@centos7t01 ~]$ cat /etc/redhat-release
CentOS Linux release 7.6.1810 (Core)
[me@centos7t01 ~]$

```
* Install rust and cargo

```
sudo yum install -y cargo rust
```

* Install apis depended library
```
sudo yum install -y openssl-devel 
```
* Clone the source directly from apis repo using https.

```
git clone https://github.com/google-apis-rs/apis.git
```
* Compile the source code

```
make tests
```
* End

# Using the apis
* start
* end