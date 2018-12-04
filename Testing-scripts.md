This wiki page holds the relevant information about the scripts developed for testing purposes in the Communications pilot. Below, we describe the different tools provided and their use.

# users.py
Python script used to generate or remove users through the service REST API. This script can be used from the outside, it is not included in the service deployed.

## Dependencies
To run the script, some dependencies must be installed:

- **Python3 and pip:**
```
sudo apt install python3-pip
```

- **Configure locales:** 

This might be needed in case of error when installing next dependency.
```
export LC_ALL="en_US.UTF-8"
export LC_CTYPE="en_US.UTF-8"
sudo dpkg-reconfigure locales
```

- **Requests module:**
```
pip3 install requests
```


## Comands available
- `python3 users.py add_user <start_user> <stop_user> <service_URI>`
	
	For example, the command `python3 users.py add_user 1 3 5gtango.quobis.com` will create 3 users (5gtango1, 5gtango2, 5gtango3) against the service deployed under the domain `5gtango.quobis.com`.

- `python3 users.py remove_user <start_user> <stop_user> <service_URI>`
	For example, the command `python3 users.py remove_user 1 3 5gtango.quobis.com` will remove 3 users (5gtango1, 5gtango2, 5gtango3) against the service deployed under the domain `5gtango.quobis.com`.
