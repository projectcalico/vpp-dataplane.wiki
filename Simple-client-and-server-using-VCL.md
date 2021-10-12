A simple VCL client which sends some data to the server and the server simply echoes is back. The purpose is to illustrate the most basic call flow within VCL. Not to be used (nor useful) for any serious applications. For more details, refer to the **[Further Reading](https://github.com/projectcalico/vpp-dataplane/wiki/Simple-client-and-server-using-VCL#further-reading)** section at the end.


# server.c

```
#include <unistd.h>
#include <errno.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <stdlib.h>
#include <stdio.h>
#include <string.h>
#include <time.h>
#include <ctype.h>
#include <sys/stat.h>
#include <arpa/inet.h>
#include <vcl/vppcom.h>

int
main (int argc, char **argv)
{
  int rv, i;
  int ctrl_fd, client_fd;
  struct sockaddr_in server_addr, client_addr;
  vppcom_endpt_t endpt, client_endpt;
  char buf[1024];

  /* initialize the server socket address */
  memset (&server_addr, 0, sizeof (server_addr));
  server_addr.sin_family = AF_INET;
  inet_pton (AF_INET, argv[1], &server_addr.sin_addr);
  server_addr.sin_port = atoi(argv[2]);

  /* initialize the VCL server endpoint data structure with the server address details */
  memset (&endpt, 0, sizeof (endpt));
  endpt.is_ip4 = 1;
  endpt.ip = (uint8_t *) &server_addr.sin_addr;
  endpt.port = (uint16_t) server_addr.sin_port;

  printf ("Server IP = %s Port = %d\n", inet_ntoa(server_addr.sin_addr), server_addr.sin_port);

  printf ("Creating VCL app....\n");
  /* this will show up as "simple_server" in vpp with "sh app" */
  rv = vppcom_app_create ("simple_server");
  if (rv) {
    printf ("vppcom_app_create() failed:%d", rv);
    exit(1);
  }

  printf ("Creating VCL session...\n");
  ctrl_fd = vppcom_session_create (VPPCOM_PROTO_TCP, 0 /* is_blocking */);
  if (ctrl_fd < 0) {
    printf ("vppcom_session_create() failed:%d\n", ctrl_fd);
    exit(1);
  }

  printf ("Bind...\n");
  rv = vppcom_session_bind (ctrl_fd, &endpt);
  if (rv < 0) {
    printf ("vppcom_session_bind() failed:%d\n", rv);
    exit(1);
  }

  printf ("Listen...\n");
  rv = vppcom_session_listen (ctrl_fd, 10);
  if (rv < 0) {
    printf ("vppcom_session_listen() failed:%d\n", rv);
    exit(1);
  }

  printf ("Waiting for client connection...\n");
  client_fd = vppcom_session_accept (ctrl_fd, &client_endpt, 0);
  if (client_fd < 0) {
    printf ("vppcom_session_accept() failed:%d\n", client_fd);
    exit(1);
  }

  printf ("Got a client connection!!!!\n\n");

  memset (buf, 0, sizeof(buf));
  rv = vppcom_session_read (client_fd, buf, sizeof(buf));
  if (rv < 0) {
    printf ("vppcom_session_read() failed:%d\n", rv);
    exit(1);
  }
  printf ("Received from client: %s\n", buf);

  printf ("Echoing it back to client...\n\n");
  rv = vppcom_session_write (client_fd, buf, strlen(buf));

  printf ("Cleaning up app...\n");
  vppcom_app_destroy ();
  printf ("DONE!\n");

  return 0;
}
```



# client.c

```
#include <unistd.h>
#include <errno.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <stdio.h>
#include <time.h>
#include <arpa/inet.h>
#include <vcl/vppcom.h>

int
main (int argc, char **argv)
{
  int rv;
  int fd;
  struct sockaddr_in server_addr;
  vppcom_endpt_t server_endpt;
  char buf[1024];

  printf("server ip = %s port = %s\n\n", argv[1], argv[2]);

  /* initialize server socket address */
  memset (&server_addr, 0, sizeof (server_addr));
  server_addr.sin_family = AF_INET;
  inet_pton (AF_INET, argv[1], &server_addr.sin_addr);
  //server_addr.sin_port = htons (atoi (argv[2]));
  server_addr.sin_port = atoi (argv[2]);

  /* initialize the VCL server endpoint data structure with the server address details */
  memset (&server_endpt, 0, sizeof (server_endpt));
  server_endpt.is_ip4 = 1;
  server_endpt.ip = (uint8_t *) & server_addr.sin_addr;
  server_endpt.port = (uint16_t) server_addr.sin_port;

  printf ("Creating VCL app...\n");
  /* this will show up as "simple_client" in vpp with "sh app" */
  rv = vppcom_app_create ("simple_client");
  if (rv < 0) {
    printf ("vppcom_app_create() failed: %d", rv);
    exit(1);
  }

  printf("Creating VCL session...\n");
  if ( (fd = vppcom_session_create (VPPCOM_PROTO_TCP, 0 /* is_blocking */)) < 0 ) {
    printf("vppcom_session_create() ctrl session: %d", fd);
    exit(1);
  }

  printf("Connecting to server...\n");
  rv = vppcom_session_connect (fd, &server_endpt);
  if (rv < 0 ) {
    printf("vppcom_session_connect() failed: %d\n", rv);
    exit(1);
  }

  /* send some data to server */
  char *s = "Hello there!";
  printf("Sending data to server: %s\n\n", s);
  rv = vppcom_session_write (fd, s, strlen(s));
  if ( rv < 0 ) {
    printf("write failed: %d\n", rv);
    exit(1);
  }

  /* read server's reply */
  memset (buf, 0, sizeof(buf));
  rv = vppcom_session_read (fd, buf, sizeof(buf));
  if ( rv < 0 ) {
    printf("read failed: %d\n", rv);
    exit(1);
  }
  printf("Server replied with: %s\n", buf);

  /* cleanup */
  vppcom_app_destroy ();
  return 0;
}
```


# How to build

Make sure vpp-dev and libvppinfra-dev are installed.

```
gcc client.c -lvppcom -o client
gcc server.c -lvppcom -o server
```



# How to test

The simplest way test is to run vpp and then create and configure loopback interfaces for the client and server.

Add the following to vpp's startup.conf file and start vpp:

```
session {
  enable
  use-app-socket-api
}
```

Configure the loopback interfaces in vpp:

```
vpp# create loopback interface
loop0
vpp# set interface ip address loop0 192.168.100.100/24
vpp# set interface state loop0 up
vpp# create loopback interface
loop1
vpp# set interface ip address loop1 10.10.10.10/8
vpp# set interface state loop1 up
vpp# sh int
              Name               Idx    State  MTU (L3/IP4/IP6/MPLS)     Counter          Count
local0                            0     down          0/0/0/0
loop0                             1      up          9000/0/0/0
loop1                             2      up          9000/0/0/0
vpp#
```

Next, create namespaces for the client and server:

```
vpp# app ns add id 123 secret 0 sw_if_index 1 if loop0
vpp# app ns add id 321 secret 0 sw_if_index 2 if loop1
```

This will create the corresponding socket files on the host:

```
vpp# sh app ns
Index Secret Interface Id      Netns Socket
0     0      DELETED   default (nil) /run/vpp/app_ns_sockets/default
1     0      loop0     123     (nil) /run/vpp/app_ns_sockets/123
2     0      loop1     321     (nil) /run/vpp/app_ns_sockets/321
vpp#
```


## How to run server

First, create the vcl config file:

```
$ cat vcl_server.conf
vcl {
  app-scope-local
  app-scope-global
  app-socket-api /run/vpp/app_ns_sockets/321
}
```

Note that /run/vpp/app_ns_sockets/321 is the socket created for the server.


Then, run the server as follows:

```
$ sudo VCL_CONFIG=./vcl_server.conf ./server <IP> <port>
```

For our server, it will be:

```
$ sudo VCL_CONFIG=./vcl_server.conf ./server 10.10.10.10 1234
```



## client

First, create the vcl config file:

```
$ cat vcl_client.conf
vcl {
  app-scope-local
  app-scope-global
  app-socket-api /run/vpp/app_ns_sockets/123
}
```

Note that /run/vpp/app_ns_sockets/123 is the socket created for the client.

Then, run the client as follows from another terminal window:

```
$ sudo VCL_CONFIG=./vcl_client.conf ./client <SERVER IP> <SERVER PORT>
```

In our case, it will be:

```
$ sudo VCL_CONFIG=./vcl_client.conf ./client 10.10.10.10 1234
```


# Sample run

Here's how a successful test run will look like:

## server

```
ubuntu@ip-172-31-18-157:~/simple_vcl$ sudo VCL_CONFIG=./vcl_server.conf ./server 10.10.10.10 1234
Server IP = 10.10.10.10 Port = 1234
Creating VCL app....
Creating VCL session...
Bind...
Listen...
Waiting for client connection...

Got a client connection!!!!

Received from client: Hello there!
Echoing it back to client...

Cleaning up app...
DONE!
ubuntu@ip-172-31-18-157:~/simple_vcl$
```

## client

```
$ sudo VCL_CONFIG=./vcl_client.conf ./client 10.10.10.10 1234
server ip = 10.10.10.10 port = 1234

Creating VCL app...
Creating VCL session...
Connecting to server...
Sending data to server: Hello there!

Server replied with: Hello there!
$
```



# Further Reading

* https://wiki.fd.io/view/VPP/HostStack/VCL
* ${vpp}src/plugins/hs_apps/vcl/vcl_test_{server,client}.c