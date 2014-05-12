# Smrt Testing

1. perform a cif-smrt initial test run:

    ```bash
    $ sudo -u cif cif-smrt --randomstart 0 --consolemode -d -r /opt/cif/etc/rules/default
    [2014-04-19T16:00:51,868Z][INFO]: cleaning up tmp...
    [2014-04-19T16:00:52,012Z][INFO]: generating ping request...
    [2014-04-19T16:00:52,077Z][INFO]: sending ping...
    [2014-04-19T16:00:52,089Z][INFO]: ping returned
    [2014-04-19T16:00:52,106Z][INFO]: processing: bin/cif-smrt -d -r /opt/cif/etc/rules/default/bruteforceblocker.cfg -f ssh
    [2014-04-19T16:00:52,427Z][INFO]: starting at: 2014-04-19T00:00:00Z
    [2014-04-19T16:00:52,431Z][INFO]: processing...
    [2014-04-19T16:00:54,532Z][INFO]: building events: 1273
    [2014-04-19T16:00:55,335Z][INFO]: sending: 78
    [2014-04-19T16:00:55,955Z][INFO]: took: ~0.921849
    [2014-04-19T16:00:55,956Z][INFO]: rate: ~84.6125558524227 o/s
    [2014-04-19T16:00:55,956Z][INFO]: processing: bin/cif-smrt -d -r /opt/cif/etc/rules/default/drg.cfg -f ssh
    ...
    ```