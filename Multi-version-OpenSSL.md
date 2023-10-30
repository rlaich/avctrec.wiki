### Install OpenSSL without change system installed version
 - Ref
    - 1~4
 - Prepare tools
   - CentOS 7
   ```
   sudo yum install libtool perl-core zlib-devel -y
   ```
   - Ubuntu 21.04 (Should work on 20.04)
   ```
   sudo apt-get install make build-essential checkinstall zlib1g-dev
   ```
   - CentOS 6
   ```
   sudo yum -y install perl gcc zlib-devel zlib
   ```
    
 - Download package and install (lasted version is 1.1.1l at 2021/09/23)
    ```
    cd /usr/local/src
    wget https://www.openssl.org/source/openssl-1.1.1l.tar.gz
    tar -zxf openssl-1.1.1l.tar.gz
    cd openssl-1.1.1l
    ./config --api=0.9.8 enable-ssl-trace enable-weak-ssl-ciphers --prefix=/usr/local/openssl_1.1.1l -Wl,-rpath,/usr/local/openssl_1.1.1l/lib --openssldir=/usr/local/openssl_1.1.1l/ssl
    make
    # make test is optional
    make test
    make install
    ```
    - --api=0.9.8 enable-ssl-trace enable-weak-ssl-ciphers : support old version
    - --prefix=/usr/local/openssl_1.1.1l -Wl,-rpath,/usr/local/openssl_1.1.1l/lib --openssldir=/usr/local/openssl_1.1.1l/ssl : user defined install path with runtime lib path

### Run time using specified version OpenSSL
 - Ref
    - 5~7
 - Test environment
    - Python3.7(or later)
    ```
    import subprocess
    import os
 
    # copy current system environment variables
    myenv            = os.environ.copy()
    openssl_bin_path = '/usr/local/openssl_1.1.1l/bin'

    # add specified OpenSSL bin path at the first of PATH variable
    env_path_ori     = myenv['PATH']
    myenv['PATH']    = openssl_bin_path + ':' + env_path_ori

    # Using env variable when run command in subprocess
    runtime_openssl = subprocess.check_output(["openssl","version"],env=myenv).decode("utf-8").rstrip()
    print('Using specified openssl at path %s'%openssl_bin_path)
    ```
 - Python runtime result
   ```
   [root@localhost]# python3.7
   Python 3.7.4 (default, Jul 23 2019, 12:43:34) 
   [GCC 4.4.7 20120313 (Red Hat 4.4.7-23)] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>> import os
   >>> import subprocess
   >>> myenv            = os.environ.copy()
   >>> openssl_bin_path = '/usr/local/openssl_1.1.1l/bin'
   >>> env_path_ori     = myenv['PATH']
   >>> myenv['PATH']    = openssl_bin_path + ':' + env_path_ori
   >>> subprocess.check_output(["openssl","version"],env=myenv).decode("utf-8").rstrip()
   'OpenSSL 1.1.1l  24 Aug 2021'
   >>> subprocess.check_output(["which","openssl"],env=myenv).decode("utf-8").rstrip()
   '/usr/local/openssl_1.1.1l/bin/openssl'
   >>> 

   ```

***
### Reference
1. https://support.huaweicloud.com/devg-kunpengaccel/kunpengaccel_16_0032.html
2. https://cloudwafer.com/blog/installing-openssl-on-ubuntu-16-04-18-04/
3. https://serverfault.com/questions/305503/installing-2-versions-openssl-simultaneously
4. https://www.twblogs.net/a/5d7e2999bd9eee541c34611d
5. https://www.itread01.com/content/1542922146.html
6. https://askubuntu.com/questions/572297/usr-bin-or-bin-priority
1. https://wiki.openssl.org/index.php/Compilation_and_Installation