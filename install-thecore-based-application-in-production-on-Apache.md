## Prerequisites

Please be sure to have created a [Production Environment](https://github.com/gabrieletassoni/thecore/wiki/Setup-a-production-environment-in-Ubuntu).

## Download and run the installer

```shell
bash <(curl -s https://raw.githubusercontent.com/gabrieletassoni/thecore_setup_templates/master/bin/install_in_production)
```
Optional: maybe you need to go inside a container in which this application is installed:

```shell
while [[ $CONTAINERNAME == '' ]]
do
    read -p "Please enter container name to open: " CONTAINERNAME
done 

lxc exec "$CONTAINERNAME" -- sudo -i -u ubuntu
```