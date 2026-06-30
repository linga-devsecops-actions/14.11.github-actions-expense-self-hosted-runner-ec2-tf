* We creating ec2 instance and attach it to github actions


github.com/orgs/joindevops-actions/repositories
```
click on 'joindevops-actions->settings->actions--> runners->create self-hosted runner
select linux and run below commands
```

* How to see execution or installation of server? 
```
sudo less /var/log/messages
```

# Download
* Create a folder
```
$ mkdir actions-runner && cd actions-runner
```

* Download the latest runner package
```
$ curl -o actions-runner-linux-x64-2.335.1.tar.gz -L https://github.com/actions/runner/releases/download/v2.335.1/actions-runner-linux-x64-2.335.1.tar.gz
```

# Optional: Validate the hash
```
$ echo "4ef2f25285f0ae4477f1fe1e346db76d2f3ebf03824e2ddd1973a2819bf6c8cf  actions-runner-linux-x64-2.335.1.tar.gz" | shasum -a 256 -c
```

* Extract the installer
```
$ tar xzf ./actions-runner-linux-x64-2.335.1.tar.gz
```


# Configure
* Create the runner and start the configuration experience
```
$ ./config.sh --url https://github.com/linga-devsecops-actions --token BJ2A47D7OB3UR37YPMQDIVDKIKR5I
```

# Last step, run it!
```
$ ./run.sh
```
# Using your self-hosted runner: Use this YAML in your workflow file for each job
```
runs-on: self-hosted
```


* We can replace ./run.sh with below service.

* configuring runner manually using service.
```
sudo vim /etc/systemd/system/runner.service
```
```
[Unit]
Description=GitHub Actions Runner
After=network.target

[Service]
Type=simple
User=ec2-user
WorkingDirectory=/home/ec2-user/actions-runner
ExecStart=/home/ec2-user/actions-runner/run.sh
Restart=always

[Install]
WantedBy=multi-user.target
```
```
sudo systemctl enable runner
```
```
sudo systemctl start runner
```
```
sudo systemctl status runner
```


# Using your self-hosted runner
```
*  Use this YAML in your workflow file for each job
runs-on: self-hosted
```

# Another option to enable:
```
github.com/orgs/joindevops-actions/repositories

click on 'joindevops-actions->settings->actions--> runner group->default -> select 'allow public repositories`
```
