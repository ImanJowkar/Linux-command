# Gitlab

[gitlab-repo](https://packages.gitlab.com/gitlab/gitlab-ce/ubuntu/resolute/pool/main/g/gitlab-ce/)
[gitlab-runner-repo](https://packages.gitlab.com/runner/gitlab-runner)

```sh
# check for dependency
dpkg-deb -f ./gitlab-runner_19.6.3-1_amd64.deb Depends Pre-Depends Recommends
dpkg-deb -f ./gitlab-runner_19.6.3-1_amd64.deb Depends Pre-Depends Recommends

apt install --simulate ./gitlab-runner_amd64.deb



# in rpm 
rpm -qpR ./gitlab-runner.rpm
sudo dnf install --assumeno ./gitlab-runner.rpm


```



![alt text](img/1.png)
![alt text](img/2.png)

















