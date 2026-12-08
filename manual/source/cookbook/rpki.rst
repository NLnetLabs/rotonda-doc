===============
RPKI Monitoring
===============


Goal
----

Perform RPKI Route Origin Validation on incoming routes, and act on changes in
the RPKI.


Introduction
------------

For incoming routes, Rotonda can perform RPKI ROV and store the results (ie.,
Valid, Invalid, or NotFound). This is done by configuring an RTR connection to
an RPKI validator, and configuring the Roto filter to perform the ROV.

Note that Rotonda does not automatically 'drop invalids'; one could do so
using a Roto filter, however.



Configure RTR
-------------

.. code::

    [unit.rtr]
    type = "rtr-tcp-in"
    TODO = TODO



Roto filter
-----------

To perform ROV and store the result, regardless of what that result is, the
Roto filter looks like this:

.. code:: roto

    filter rib_in_ipv4_unicast(
        nlri: Ipv4Prefix,
        route: Route,
        ingress_info: IngressInfo,
    ) {
        rpki.rov(route);
        accept
    }


To use the ROV result, for example to only store ROV Invalids for specific
monitoring purposes, one could use:

.. code:: roto

    filter rib_in_ipv4_unicast(
        nlri: Ipv4Prefix,
        route: Route,
        ingress_info: IngressInfo,

    ) {
        rpki.rov(route);
        if route.rov_status().is_invalid() {
            accept
        } else {
            reject
        }
    }


Acting on changes in RPKI
-------------------------

The previous snippets show how to perform ROV on route information flowing in,
but Rotonda can also act on new *RPKI information* flowing in.
