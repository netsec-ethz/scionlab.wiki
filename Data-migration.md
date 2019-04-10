Data comes from two projects:
- scion-web
- old coordinator

To push the data to the new coordinator, we first migrate the data from scion-web and then from the old coordinator.

## Infrastructure
There are several caveats:
- We need to identify some entities, as the FK in one domain will not correspond to the FK in the other. E.g. if AS 1234 is part of ISD with PK 3, we need to read its ISD id, find it in the new DB domain, and use its PK. Identification will be done as follows:
  - ISDs: identified by ISD id
  - ASes: identified by AS id
  - Hosts: by public IP address (if needed)
  - Border Router: per AS, then by internal port
  - Interfaces: per border router, then by interface number / ID
  - Attachment Point: per AS, then assume unique AP
- We need to keep the same TRCs for the ISDs, and the same keys for the ASes.
- We need to have the same CA for the VPN access; imported as (password protected) key/cert files
  - the server keys/certs should be the same to have continuous operation (otherwise clients need to restart)
  - ditto for same for server DH params (imported by not touching the dh.pem files on the attachment point hosts, should be automatic)

In the scion-web DB we have the following:
- AS topology (json file)
- TRCs
- AS certificate
- AS keys
  - as-sig 
  - as-decrypt
  - master0
  - master1
- AS core keys
  - online
  - offline
  - core-sig

The migration would assume it starts with no data in the DB. Otherwise we have to slightly change some steps.
The migration could look like this:
- [optional] Create simple model for the existing old scion-web DB (only the necessary PKs)
- Create a manage.py command
- Load the old data graph
- Create ISDs
- Create ASes (user=admin)
- With the topology per AS we can create all hosts, services, border routers and interfaces (+ links)
- Create an attachment point for the 4 ASes we have now (hardcoded list?), insert DH parameters + certificates

# User ASes

The Coordinator DB contains the following:
- Users / accounts (account IDs / secrets)
- ISDs (no more than from infrastructure)
- ASes
  - user email
  - public ip
  - port
  - label
  - installation type
  - created / updated timestamps *(I don't find a correspondence for these)*
  - configuration version
- Connections 
  - is vpn
  - user AS IP address
  - attachment point IP address

The migration would assume the infrastructure is in the DB already. It could look like this:

- Create a new manage.py command
- We first load the users via SQL, and create all of them on the new DB.
  - account ID and secret must be placed there?
  - ~set the password to something invalid. We will have to ask them to log in and change it.~
  - set the password hash to the old one and we will use the same hashing method for the new coordinator. ([#75](https://github.com/netsec-ethz/scionlab/issues/75))
- Load the ASes. Load the connections and connect them to ASes in memory (we only have ~800 ASes and ~400 connections)
- Create ASes (with default services and 1 host)
  - Find Users, ISDs, APs
  - The configuration version of the host will be the old one+1
  - Also find the border router and create the interface
  - We do not need to preserve the user AS certificates if we generate new ones with a version high enough. Otherwise we will need to load them from a given directory.
  - We don't need the `openvpn_ccd` files.