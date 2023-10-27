# Monitor Docker resouces usage

## Container usage

  ### example:
    
    docker stats project_buildbot

  ### result:

    CONTAINER ID   NAME              CPU %     MEM USAGE / LIMIT   MEM %     NET I/O   BLOCK I/O        PIDS
    9822f0a2fee4   project_buildbot   0.02%     132.5MiB / 5GiB     2.59%     0B / 0B   18.6MB / 594kB   10

  ## swap usage

    free -h
    while [ 1 ]; do fre -h; sleep 300; done

  ### result:

                  total        used        free      shared  buff/cache   available
    Mem:          7.6Gi       1.5Gi       1.7Gi       271Mi       4.4Gi       5.6Gi
    Swap:          11Gi       1.0Gi        11Gi

# Configure Docker resouces usage

## Check CPU(s) number

      $ lscpu

  ## result example, CPU(s) is 8
    [root@docker Buildbot]# lscpu
    Architecture:        x86_64
    CPU op-mode(s):      32-bit, 64-bit
    Byte Order:          Little Endian
    CPU(s):              8
    On-line CPU(s) list: 0-7
    Thread(s) per core:  2
    Core(s) per socket:  4
    Socket(s):           1
    NUMA node(s):        1
    Vendor ID:           GenuineIntel
    CPU family:          6
    Model:               42
    Model name:          Intel(R) Core(TM) i7-2720QM CPU @ 2.20GHz
    Stepping:            7
    CPU MHz:             3192.922
    CPU max MHz:         3300.0000
    CPU min MHz:         800.0000
    BogoMIPS:            4389.84
    Virtualization:      VT-x
    L1d cache:           32K
    L1i cache:           32K
    L2 cache:            256K
    L3 cache:            6144K
    NUMA node0 CPU(s):   0-7
    Flags:               fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic popcnt tsc_deadline_timer aes xsave avx lahf_lm epb pti ssbd ibrs ibpb stibp tpr_shadow vnmi flexpriority ept vpid xsaveopt dtherm ida arat pln pts md_clear flush_l1d

  ## Check memory

    [root@docker Buildbot]# free -h
                  total        used        free      shared  buff/cache   available
    Mem:          7.5Gi       4.7Gi       1.9Gi       120Mi       1.0Gi       2.5Gi
    Swap:         7.8Gi       4.7Gi       3.1Gi

  ## Set limit in docker-compose.yml, give 6 CPU, and 5 G memory
    version: "3.9"
    services:
      projectbuildbot:
        image: "svteam/buildbot-master:commit_v2.2"
        network_mode: "host"
        volumes:
          - /opt:/opt
          - /home/pjc/bldbot_1st:/home/pjc/bldbot
          - /home/pjc3/pjc3_1st:/home/pjc3/pjc3
        deploy:
            resources:
                limits:
                  cpus: 6
                  memory: 5120M
        container_name: "project_buildbot"
        stdin_open: true
        tty: true

  ## Run docker-compose with parameter

    docker-compose --compatibility up -d

## SWAP file 

  ## Install note

    root@svbuildbot:/home/swap# history|grep swap
    swapon --show
    mkdir -p /home/swap
    cd /home/swap
    dd if=/dev/zero of=swapfile bs=1G count=8
    chmod 600 /home/swap/swapfile
    mkswap /home/swap/swapfile
    swapon /home/swap/swapfile
    swapon --show
    history|grep swap

## Mount swap file at boot time(Ubuntu)

  ### Enable rc.local, edit /lib/systemd/system/rc-local.service, add below 3 lines
    
    [Install] 
    WantedBy=multi-user.target
    Alias=rc-local.service

  ### Create rc.local and add swapon files command by vi  /etc/rc.local
    
    #!/bin/sh -e
    
    mkswap /home/swap/swapfile
    swapon /home/swap/swapfile

    exit 0

  ### add execute of rc.local

    chmod +x /etc/rc.local
    or
    chmod 0755 /etc/rc.local

  ### Enable service
  
    systemctl enable rc-local
    systemctl start rc-local

  ### Create link (optional)

    ln -s /lib/systemd/system/rc-local.service /etc/sysstemd/system/rc-local.service

### Ref:

- [Ubuntu execute command on boot time](http://www.gundam.com.tw/2020/12/23/ubuntu-20-04-%E9%96%8B%E6%A9%9F%E8%87%AA%E5%8B%95%E5%9F%B7%E8%A1%8C%E6%9C%8D%E5%8B%99/) 
- https://gist.github.com/darrenpmeyer/b69242a45197901f17bfe06e78f4dee3