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

The migration could look like this:
- create a script that generates (hardcoded) SCIONLab ASes, links etc.
- import only certs/keys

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

- Dump to scion-coord database (to CSV, yaml, whatever).
- We first create the users in django from the data dump
  - account ID and secret could be ignored if we don't support updating the user machine in place
  - set the password hash to the old one and we will use the same hashing method for the new coordinator. ([#75](https://github.com/netsec-ethz/scionlab/issues/75))
- Create the UserASes from the information in the data dump
  - Find Users, APs
  - create the UserAS/AP link (using the normal functionality in the models).
  - The configuration version of the host will be the old one+1
  - We do not need to preserve the user AS certificates if we generate new ones with a version high enough. Otherwise we will need to load them from a given directory.
  - We don't need the `openvpn_ccd` files.