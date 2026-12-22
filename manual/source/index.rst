Rotonda |version|
=================

.. note::

   ``Rotonda`` is under active development and features are added regularly.
   The APIs, the configuration and the ``Roto`` syntax may change between
   0.x versions.

   For more information
   on upcoming features and changes see the `ROADMAP
   <https://community.nlnetlabs.nl/t/rotonda-roadmap-for-2026/34>`__.

Rotonda 0.7 is under development
--------------------------------

Container images for Rotonda 0.7 development builds are available on `Docker
Hub <https://hub.docker.com/r/nlnetlabs/rotonda>`__. There are no .deb/.rpm packages yet.

The upcoming 0.7 release contains significant changes to the fundamental parts
that comprise Rotonda. We publish container files for development builds for
people who want to try out the new features that these fundamental changes
enable, even though some other parts are missing from those builds.

.. _See :doc:`containers` for more info.


(Re)implementation status
----------------------------

While reconnecting all the parts, some functionality from previous versions is
temporarily missing. These include:

- The **logging outputs** (file, MQTT). This will come back in a more
  ergonomic form based on recently introduced Roto features.
- **RPKI Route Origin Validation** from Roto scripts. 
- The **MRT-in** ingress unit.  


-----


Rotonda: Route collection and analysis
--------------------------------------

Rotonda collects routing information via BMP and BGP into an in-memory
database, modeled as a Routing Information Base (RIB).

Conditions for accepting incoming routes and sending
messages to log files or a MQTT stream can be created using filters with the
``Roto`` programming language. The RIB can be queried through an HTTP/JSON
API.

Future versions of Rotonda will support an on-disk database, using external
datasets in filters, reading routes from Kafka streams, and more.

Rotonda is and always will be free, open-source software.

Goals
-----

Modularity
   Rotonda applications are built by combining units into a pipeline through
   which BGP data will flow. You can filter, and store the BGP data along
   the way, and create signals based on it to send to other applications. We
   aim for units to be hot-swappable, i.e. they can be added and removed in a
   *running* Rotonda application.

   Rotonda offers units to create BGP and BMP sessions, Routing Information
   Bases (RIBs), and more.

Flexibility
   The behaviour of the units can be modeled by using a small, fun programming
   language called ``Roto``, that we created to combine flexibility and
   ease-of-use. Right now, ``Roto`` is used to define filters that run in
   the hot path of the Rotonda pipeline. It's our goal to integrate filter
   definition, configuration syntax, and query syntax into ``Roto`` scripts in
   one place. Modifying, versioning and provisioning of your ``Roto`` scripts
   should be as straight forward as possible.

Tailored Performance
   All data structures come with a trade-off between space and time, and
   Rotonda is no exception. Rotonda aims to offer units that perform the
   same task, but with different performance characteristics, so that you can
   optimize for your needs, be it a high-volume, low latency installation or a
   small installation in a constraint environment.

Observability
   All Rotonda units will have their own finely-grained logging capabilities,
   and some have built-in queryable JSON API interfaces to give information
   about their current state and content through Rotonda’s built-in HTTP
   server. Signals can be sent to other applications. Moreover, Rotonda aims
   to offer true observability by allowing the user to trace BMP/BGP packets
   start-to-end through the whole pipeline.

Storage Persistence
   By default a Rotonda application stores all the data that you want to
   collect in memory. It should be possible to configure parts to persist
   to another storage location, such as files or a database. Whether you put
   RIBs to files or in a database, you can should still be able to query it
   transparently with ``Roto``.

External Data Sources
   ``Roto`` filter units should be able to make decisions based on real-time
   external data sources. Similarly filter units should be able to make
   decisions based on data present in multiple RIBs. External data sources
   can be, among others, files, databases or even a RIB backed by an RTR
   connection.

Robustness & Scalability
   Multiple Rotonda instances should be able to synchronize or shard data via
   an AVRO-based protocol, that we dubbed ``rotoro``.

Security & Safety
   Rotonda applications will be able to use data provided by the RPKI through
   connections with tools like Routinator and Krill. Besides that, Rotonda
   supports BGPsec out of the box. Again, no patching or recompiling required.

Open-source with professional support services
   NLnet Labs offers `professional support and consultancy
   services <https://www.nlnetlabs.nl/services/contracts/>`__ with a
   service-level agreement. Rotonda is liberally licensed under the
   `Mozilla Public License 2.0 <https://codeberg.org/NLnetLabs/rotonda/blob/main/LICENSE>`__.

   .. only:: html

      |mastodon|

      .. |mastodon| image:: https://img.shields.io/mastodon/follow/109262826617293067?domain=https%3A%2F%2Ffosstodon.org&style=social
         :alt: Mastodon
         :target: https://fosstodon.org/@nlnetlabs

.. image:: img/rotonda-illustrative-icon.png
   :width: 60%
   :align: center
   :alt: Rotonda

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Installation
   :name: toc-installation

   installation
   building

.. toctree::
   :hidden:
   :titlesonly:
   :caption: Quick Start
   :name: toc-quick-start

   quickstart

.. toctree::
   :caption: Cookbook
   :glob:

   ``cookbooks
   cookbook/grafana


``.. toctree::
``   :maxdepth: 2
``   :hidden:
``   :caption: Application
``   :name: toc-application
``
``   application

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: Components
   :name: toc-components
   :glob:

   components/*

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Configuration
   :name: toc-configuration
   
   configuration

.. toctree::
   :maxdepth: 3
   :hidden:
   :caption: HTTP services
   :name: toc-http-api
   :glob:

   api/*

.. toctree::
   :maxdepth: 2
   :hidden:
   :caption: Roto Language
   :name: toc-roto
   :glob:

   roto/*
   roto/02_rotonda_std/*
