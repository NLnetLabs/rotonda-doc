For this quick start we assume that you already have installed Rotonda with
one of the methods described in the (see :doc:`Installation </installation>`)
section.

We will be invoking the Rotonda binary directly only, so either it needs to
live in your PATH environment variable, or you need to know the exact location
of the binary. If you used one of the packages you should be able to invoke
``rotonda`` in a shell directly. If you've installed with by using ``cargo``,
you may have to reload your shell before this works.

Configuration
-------------

Next up, we need an actual configuration file. If you've installed a package,
you will have a directory ``/etc/rotonda``, which will contain a file
``rotonda.conf``.

If you have built Rotonda with ``cargo install``, or from source, you should
create the directory ``/etc/rotonda`` yourself. You can copy the configuration
need for this quick start from the `Rotonda Codeberg repository <https://
codeberg.org/ NlnetLabs/rotonda/>`_.

Alternatively you can use this ``rotonda.conf``:

.. code-block:: toml

	http_listen = ["[::1]:8080"]
	
	[units.bmp-in]
	type = "bmp-tcp-in"
	listen = "[::]:11019"

	[units.rib]
	type = "rib"
	sources = ["bmp-in"]

	[targets.null]
	type = "null-out"
	sources = ["rib"]

Starting a Rotonda instance
===========================

So, let’s invoke the binary directly. By default the binary will run as daemon
in the foreground, i.e. it will not exit unless you explicit kill by sending a
SIGINT signal, normally invoked by issuing a ``ctrl-c`` in the shell instance
that is running it. Let’s try:

.. code-block:: text

	$ rotonda -c /etc/rotonda/rotonda.conf

Hopefully you’ll see output like this:

.. code-block:: text

    no roto scripts path to load filters from
    Starting target 'null'
    Starting unit 'rib'
    Starting unit 'bmp-in'


Congratulations! You've successfully started a Rotonda pipeline. Now, let's go
over the output to see that we actually did.

The first line tells us that we did not configure a Roto script to be used for
any filtering in our configured components. 
The next three lines, starting with "Starting" describe the components that
are being started. In our case these are a Null Target, a `bmp-tcp-in` unit
called "bmp-in", and a RIB unit called "rib".

There is more output, but the above tells us we are good to go.

Using the HTTP service
----------------------

Rotonda is now waiting for input on one of its configured and running ingress
interfaces, not very exciting. We can however inspect some of its internal
state. Open the URL to the web UI (or use curl to test it's served correctly):


    http://localhost:8080/


You should see an overview of BMP streams and BGP connections (both 0), and
the ability to click on the `Peers overview` which naturally is still empty
for now. 

Inserting data
--------------

To insert data into the Rotonda instance you have currently running you
will need a source of BMP messages, most likely a router that is able to
act as a "monitored router" (:RFC:`7854`), or a routing daemon that has that
capability. You'll have to configure that router or daemon to start a BMP
session with Rotonda to the correct IP address of the machine that rotonda
is running on (and reachable at), on port 11019. If for some reason you need
another port, you can change that port in the ``rotonda.conf`` file that is
currently used by Rotonda and restart it.

.. comment::

    TODO add this back in once we have the mrt-in reimplemented

    If you don't have a router or routing daemon with BMP capabilities at your
    disposal you can use the `mrt-file-in` connector. The next section describes this
    process.

    Using the `mrt-file-in` connector
    ---------------------------------
       

    First, you'll have to download a ``mrt`` file from somewhere. Our suggestion is to download a bview file from the `RIS (Routing Information Service) <https://ris.ripe.net>`_ project, managed and hosted by the `RIPE NCC <https://www.ripe.net>`_. One of the smallest ``mrt`` files in the whole RIS project should be `this file <https://data.ris.ripe.net/rrc26/latest-bview.gz>`_. If you download this, or any other bview file from RIS, make sure to unpack ("gunzip") it.

    The next step is to kill your Rotonda instance, and edit the configuration file to look like this:

    .. code:: toml

        http_listen = ["127.0.0.1:8080"]

        [units.mrt-in]
        type = "mrt-file-in"
        # fill out the correct path to the downloaded bview file here.
        filename = "../bview/latest-bview-rrc26"

        [units.rib]
        type = "rib"
        sources = ["mrt-in"]

        [targets.null]
        type = "null-out"
        sources = "rib"

    If you now restart Rotonda with the modified configuration, you should see
    output like this:

    .. code:: console

        Listening for HTTP connections on 127.0.0.1:8080
        Starting target 'null'
        Starting unit 'rib'
        Starting unit 'mrt-in'
        All components are ready.
        All components are running.
        processing ../bview/latest-bview-rrc26

    A few seconds later (depending on your hardware) you should see this line added to your output:

    .. code:: console

        mrt-in: done processing ../bview/latest-bview-rrc26, emitted 3501151 routes in 8s

Querying the RIB
----------------

.. tip::

    This section expects ``curl`` and ``jq`` to be available while querying
    the JSON API.

Assuming your router is now successfully sending BMP data, you should now have
routes loaded into the RIB in Rotonda. Now, we're going to query them.

The endpoints for the RIB contents are divided per AFI/SAFI:

    /ribs/{afisafi}/routes

For the unicast address families, we ask for a specific prefix:

    ribs/ipv4unicast/routes/{prefix}/{prefix_len}

    ribs/ipv6unicast/routes/{prefix}/{prefix_len}

.. warning::

    Querying for all the routes without limiting the result to a certain
    prefix might result in huge responses. If your router is sending full
    table's worth of routes to Rotonda, pick a prefix you expect to be in
    there. If you are running a smaller network or a test/lab setup,
    retrieving all routes should be OK.

Let's try a specific IPv4 prefix:

.. code:: console

	$ curl -s http://localhost:8080/api/v1/ribs/ipv4unicast/routes/213.0.0.0/16 | jq .

You should see output that starts with a field called ``"data"``, filled with
a one or more objects, that all have distinct values in their ``"ingress_id"``
field. Next to the ``"data"`` field, there should also be a field called
``"included"`` that is has an empty object (``{}``) as value.

If you get an empty "data" field in the root, you could do one of two things.
First, query for a prefix that you know is actually in the data. Or, you could
try to add another query parameter, called
``includes=moreSpecifics``, like so:

.. code:: console

	$ curl -s http://localhost:8080/api/v1/ribs/ipv4unicast/routes/21.0.0.0/8?includes=moreSpecifics

If you try a fairly large prefix, like the /8 in this example, you increase
the chance of hitting an actual prefix.

Your output should now include all more specific prefixes found for the one
requested, in the ``"include"`` field in the root of the result JSON Object.


See the :ref:`JSON endpoints documention <api/global:json endpoints>` for all
the available query and filtering options.

