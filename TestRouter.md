# Router Testing

1. start the router in debug mode:

    ```bash
    $ sudo -u cif /opt/cif/bin/cif-router -d
    [2014-04-19T15:41:04,481Z][INFO]: frontend started on: tcp://*:4961
    [2014-04-19T15:41:04,486Z][INFO]: publisher started on: tcp://*:4963
    [2014-04-19T15:41:04,487Z][INFO]: router started...
    ^C
    ```
1. in a separate terminal, test connectivity to the router using the client `ping` flag:

    ```bash
    $ cif -p
    pinging: tcp://localhost:4961...
    roundtrip: 0.332042 ms
    roundtrip: 0.345236 ms
    roundtrip: 0.391154 ms
    roundtrip: 0.371904 ms
    done...
    ```