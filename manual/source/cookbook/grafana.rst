=====================
Statistics in Grafana
=====================


Goal
----

Visualize metrics from the router via BMP in Grafana via a Rotonda endpoint.


Introduction
------------

BMP exporters send out so-called Statistics Reports on a configured interval,
e.g. every 30 seconds. These reports contain counters and gauges for many
different things the router keeps track of, for example the number of routes
in a RIB or the number of BGP UPDATES rejected because of an AS_PATH loop.

Rotonda takes these Statistics Reports and turns them into Prometheus
compatible metrics, so they can be easily integrated in Grafana for monitoring
and alerting.


This manual assumes you have a running Grafana instance.


.. note::

   The support for statistics differs from vendor to vendor. Rotonda aims to
   be vendor agnostic, and so the provided dashboard dynamically determines
   what stats are available and only plot graphs for those.


More info on which statistics are standardized in the BMP protocol can be
found in `RFC7854 <https://www.rfc-editor.org/info/rfc7854/>`_,
`RFC8671 <https://www.rfc-editor.org/info/rfc8671/>`_,
`RFC9069 <https://www.rfc-editor.org/info/rfc9069/>`_,
`RFC9069 <https://www.rfc-editor.org/info/rfc9069/>`_,
`RFC9972 <https://www.rfc-editor.org/info/rfc9972/>`_, and in the
`IANA <https://www.iana.org/assignments/bmp-parameters#statistics-types>`_
registry.

Configure Rotonda
-----------------

Rotonda processes incoming BMP Statistics Report without any specific
configuration other than the basic BMP ingress unit needed:

.. code-block::

    # rotonda.conf TODO double check

    [units.bmp_in]
    type = "bmp_tcp_in"
    listen = "[::1]:11019"


.. todo::

    The endpoint serving the prometheus metrics lives on 
    `/api/v1/ng/TODO`


Configure Grafana
-----------------

Import from repo/some/dir/grafana.json

