RIBs
====

This unit is a general purpose prefix store but is primarily intended to map
prefixes to the details of the routes to those prefixes and the source from
which they were received.

It offers a HTTP JSON API for querying and filtering the stored routes, see
:ref:`here <api/global:json endpoints>`.

There is also a simplistic :ref:`Web UI <api/global:web ui>` to explore all the stored
data.

Upstream announcements (coming in via either BGP or BMP) cause routes to be
added to the store. Upstream withdrawals cause routes to be flagged as
withdrawn in the store.

Pipeline Interaction
--------------------

The ``rib`` component ingests messages from BGP or BMP connectors, and
requires a `target` to establish a functional pipeline. Currently, the
`null-out` target is the only available target, which must be configured in
`rotonda.conf` for the system to work.

Filtering
---------

The ``RIB`` component will call, if present, roto filters based on the
AFI/SAFI type of an incoming route announcement/withdrawal. These are named
``rib_in_ipv4_unicast`` and ``rib_in_ipv6_unicast``. These can be used
individually, so if you are only interested in defining a filter for IPv6
Unicast, there is not need to define filters for the other address families.

The packaged roto example contains examples for these filters.



.. comment::

    TODO after reimplementing ROV, move this to where it makes sense

    Upon updates to the ROV status of a stored prefix, the function
    ``rib_in_rov_status_update`` is called. This happens when new RTR updates
    (responses to Serial Queries, not the initial Cache Reset synchronisation) come
    in. 

    Note that this is a ``function``, not a ``filter``: there is no return type for
    Rotonda to act upon afterwards.

    .. _roto_rov_status_update:

    .. confval:: function rib_in_rov_status_update(rov_update: RovStatusUpdate)

        .. confval:: rov_update

        Describes the previous and current :roto:ref:`RovStatus`
        (Valid/Invalid/NotFound) for a stored route. See :roto:ref:`RovStatusUpdate`
        for the available roto methods.

Configuration Options
---------------------

The ``rib`` component can be defined in the Rotonda configuration file,
like this:

.. code-block:: text

	[units.<NAME>]
	type = "rib"
	..

where ``<NAME>`` is the name of the component, to be referenced in the value
of the ``sources`` field in a receiving component.

.. confval:: sources (mandatory)

	An [``"array"``, ``"of"``, ``"upstream"``, ``"unit"``, ``"names"``] from which data will be received.

    Typically, this will be ``["bmp-in", "bgp-in"]``, or just one of the two.

