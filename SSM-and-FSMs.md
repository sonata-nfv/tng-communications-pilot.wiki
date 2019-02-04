This wiki page holds the relevant information about the SSM and FSMs built to configure the Communications pilot.

## SSM

The service specific manager is in charge of gathering all the relevant information regarding the VNFs composing the service. In this case, it is used to provide each VNF with all the IPs of the others.

## FSM

The function specific manager is in charge of the internal services configuration. 

### rp-fsm

Configures the Nginx so that it knows where the WAC is located. It also needs to know where the SFU (VNF-MS) is. and after every step is completed, it restarts the Nginx service.

### wac-fsm

Configures the Nginx inside the VNF-WAC, the QSS and the Sippo server. After this, all services are restarted.

### ds-fsm

Configures the Dispatcher so that it knows where the database is located and after that, it restarts the services.

### ms-fsm

Configures Janus so that it knows where the Sippo server and the Dispatcher are located. Then, it restarts all the services.