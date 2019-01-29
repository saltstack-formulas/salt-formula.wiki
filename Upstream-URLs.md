Initial collection was done during investigations into issue [#364](https://github.com/saltstack-formulas/salt-formula/issues/364#issuecomment-457110950).

---

### Data collated from https://repo.saltstack.com/

This data was retrieved on 2018-01-23, which I've separated by platform.  Some points worth noting:

1. I've included the URLs as-is, so not all of them will link directly, e.g.:
    1. https://repo.saltstack.com/yum/redhat/$releasever/$basearch/archive/2018.3.3
1. There are some strange entries under SUSE (39-42), which need to be removed from the page, e.g.:
    1. http://repo.saltstack.com/apt/suse/14.04/amd64/2018.3 trusty main
1. For Windows and macOS, I've excluded the links to the MD5 and SHA256 sums:
    1. These are simply appended to the download URL as `.md5` and `.sha256` respectively.
1. Fedora is not included in the breakdown because:
    1. "Packages are available in the standard Fedora repositories."

#### Debian

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
1|Latest|2|https://repo.saltstack.com/apt/debian/9/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/9/amd64/latest stretch main| 
2|Latest|3|https://repo.saltstack.com/py3/debian/9/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/debian/9/amd64/latest stretch main| 
3|Latest|2|https://repo.saltstack.com/apt/debian/8/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/8/amd64/latest jessie main| 
4|Major|2|https://repo.saltstack.com/apt/debian/9/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/9/amd64/2018.3 stretch main| 
5|Major|3|https://repo.saltstack.com/py3/debian/9/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/debian/9/amd64/2018.3 stretch main| 
6|Major|2|https://repo.saltstack.com/apt/debian/8/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/8/amd64/2018.3 jessie main| 
7|Minor|2|https://repo.saltstack.com/apt/debian/9/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/9/amd64/archive/2018.3.3 stretch main| 
8|Minor|3|https://repo.saltstack.com/py3/debian/9/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/debian/9/amd64/archive/2018.3.3 stretch main| 
9|Minor|2|https://repo.saltstack.com/apt/debian/8/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/8/amd64/archive/2018.3.3 jessie main| 

#### Red Hat / CentOS

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
10|Latest|2| | |https://repo.saltstack.com/yum/redhat/salt-repo-latest-2.el7.noarch.rpm
11|Latest|3| | |https://repo.saltstack.com/py3/redhat/salt-py3-repo-latest-2.el7.noarch.rpm
12|Latest|2| | |https://repo.saltstack.com/yum/redhat/salt-repo-latest-2.el6.noarch.rpm
13|Major|2| | |https://repo.saltstack.com/yum/redhat/salt-repo-2018.3-1.el7.noarch.rpm
14|Major|3| | |https://repo.saltstack.com/py3/redhat/salt-py3-repo-2018.3-1.el7.noarch.rpm
15|Major|2| | |https://repo.saltstack.com/yum/redhat/salt-repo-2018.3-1.el6.noarch.rpm
16|Minor|2|https://repo.saltstack.com/yum/redhat/7/x86\_64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|https://repo.saltstack.com/yum/redhat/$releasever/$basearch/archive/2018.3.3| 
17|Minor|3|https://repo.saltstack.com/py3/redhat/7/x86\_64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|https://repo.saltstack.com/py3/redhat/$releasever/$basearch/archive/2018.3.3| 
18|Minor|2|https://repo.saltstack.com/yum/redhat/6/x86\_64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|https://repo.saltstack.com/yum/redhat/$releasever/$basearch/archive/2018.3.3| 

#### Ubuntu

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
19|Latest|2|https://repo.saltstack.com/apt/ubuntu/18.04/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/18.04/amd64/latest bionic main| 
20|Latest|2|https://repo.saltstack.com/apt/ubuntu/16.04/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/16.04/amd64/latest xenial main| 
21|Latest|3|https://repo.saltstack.com/py3/ubuntu/18.04/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/ubuntu/18.04/amd64/latest bionic main| 
22|Latest|3|https://repo.saltstack.com/py3/ubuntu/16.04/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/ubuntu/16.04/amd64/latest xenial main| 
23|Latest|2|https://repo.saltstack.com/apt/ubuntu/14.04/amd64/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/14.04/amd64/latest trusty main| 
24|Major|2|https://repo.saltstack.com/apt/ubuntu/18.04/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/18.04/amd64/2018.3 bionic main| 
25|Major|2|https://repo.saltstack.com/apt/ubuntu/16.04/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/16.04/amd64/2018.3 xenial main| 
26|Major|3|https://repo.saltstack.com/py3/ubuntu/18.04/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/ubuntu/18.04/amd64/2018.3 bionic main| 
27|Major|3|https://repo.saltstack.com/py3/ubuntu/16.04/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/ubuntu/16.04/amd64/2018.3 xenial main| 
28|Major|2|https://repo.saltstack.com/apt/ubuntu/14.04/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/14.04/amd64/2018.3 trusty main| 
29|Minor|2|https://repo.saltstack.com/apt/ubuntu/18.04/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/18.04/amd64/archive/2018.3.3 bionic main| 
30|Minor|2|https://repo.saltstack.com/apt/ubuntu/16.04/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/16.04/amd64/archive/2018.3.3 xenial main| 
31|Minor|3|https://repo.saltstack.com/py3/ubuntu/18.04/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/ubuntu/18.04/amd64/archive/2018.3.3 bionic main| 
32|Minor|3|https://repo.saltstack.com/py3/ubuntu/16.04/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/ubuntu/16.04/amd64/archive/2018.3.3 xenial main| 
33|Minor|2|https://repo.saltstack.com/apt/ubuntu/14.04/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/ubuntu/14.04/amd64/archive/2018.3.3 trusty main| 

#### SUSE

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
34|Latest|2| |http://repo.saltstack.com/opensuse/SLE\_12\_SP2/systemsmanagement:saltstack:products.repo| 
35|Latest|2| |http://repo.saltstack.com/opensuse/SLE\_11\_SP4/systemsmanagement:saltstack:products.repo| 
36|Latest|2| |http://repo.saltstack.com/opensuse/openSUSE\_Leap\_42.2/systemsmanagement:saltstack:products.repo| 
37|Latest|2| |http://repo.saltstack.com/opensuse/openSUSE\_Leap\_42.3/systemsmanagement:saltstack:products.repo| 
38|Latest|2| |http://repo.saltstack.com/opensuse/openSUSE\_Tumbleweed/systemsmanagement:saltstack:products.repo| 
39|[N/A]|2|https://repo.saltstack.com/apt/suse/14.04/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/suse/14.04/amd64/2018.3 trusty main| 
40|[N/A]|2|https://repo.saltstack.com/apt/suse/12.04/amd64/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/suse/12.04/amd64/2018.3 precise main| 
41|[N/A]|2|https://repo.saltstack.com/apt/suse/14.04/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/suse/14.04/amd64/archive/2018.3.3 trusty main| 
42|[N/A]|2|https://repo.saltstack.com/apt/suse/12.04/amd64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/suse/12.04/amd64/archive/2018.3.3 precise main| 

#### Windows

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
43|Latest|2| | |https://repo.saltstack.com/windows/Salt-Minion-2018.3.3-Py2-AMD64-Setup.exe
44|Latest|2| | |https://repo.saltstack.com/windows/Salt-Minion-2018.3.3-Py2-x86-Setup.exe
45|Latest|3| | |https://repo.saltstack.com/windows/Salt-Minion-2018.3.3-Py3-AMD64-Setup.exe
46|Latest|3| | |https://repo.saltstack.com/windows/Salt-Minion-2018.3.3-Py3-x86-Setup.exe

#### macOS

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
47|Latest|2| | |https://repo.saltstack.com/osx/salt-2018.3.3-py2-x86\_64.pkg
48|Latest|3| | |https://repo.saltstack.com/osx/salt-2018.3.3-py3-x86\_64.pkg

#### Amazon Linux

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
49|Latest|2| | |https://repo.saltstack.com/yum/amazon/salt-amzn2-repo-latest-2.amzn2.noarch.rpm
50|Latest|2| | |https://repo.saltstack.com/yum/amazon/salt-amzn-repo-latest-2.amzn1.noarch.rpm
51|Major|2| | |https://repo.saltstack.com/yum/amazon/salt-amzn2-repo-2018.3-2.amzn2.noarch.rpm
52|Major|2| | |https://repo.saltstack.com/yum/amazon/salt-amzn-repo-2018.3-1.amzn1.noarch.rpm
53|Minor|2|https://repo.saltstack.com/yum/amazon/2/x86\_64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|https://repo.saltstack.com/yum/amazon/2/$basearch/archive/2018.3.3| 
54|Minor|2|https://repo.saltstack.com/yum/amazon/latest/x86\_64/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|https://repo.saltstack.com/yum/amazon/latest/$basearch/archive/2018.3.3| 

#### Raspbian

#|Pin|Py|Key|Repo|Direct
-----|-----|-----|-----|-----|-----
55|Latest|2|https://repo.saltstack.com/apt/debian/9/armhf/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/9/armhf/latest stretch main| 
56|Latest|3|https://repo.saltstack.com/py3/debian/9/armhf/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/debian/9/armhf/latest stretch main| 
57|Latest|2|https://repo.saltstack.com/apt/debian/8/armhf/latest/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/8/armhf/latest jessie main| 
58|Major|2|https://repo.saltstack.com/apt/debian/9/armhf/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/9/armhf/2018.3 stretch main| 
59|Major|3|https://repo.saltstack.com/py3/debian/9/armhf/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/debian/9/armhf/2018.3 stretch main| 
60|Major|2|https://repo.saltstack.com/apt/debian/8/armhf/2018.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/8/armhf/2018.3 jessie main| 
61|Minor|2|https://repo.saltstack.com/apt/debian/9/armhf/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/9/armhf/archive/2018.3.3 stretch main| 
62|Minor|3|https://repo.saltstack.com/py3/debian/9/armhf/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/py3/debian/9/armhf/archive/2018.3.3 stretch main| 
63|Minor|2|https://repo.saltstack.com/apt/debian/8/armhf/archive/2018.3.3/SALTSTACK-GPG-KEY.pub|http://repo.saltstack.com/apt/debian/8/armhf/archive/2018.3.3 jessie main| 