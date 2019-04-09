Data comes from two projects:
- scion-web
- old coordinator

To push the data to the new coordinator, we first migrate the data from scion-web and then from the old coordinator. There are several caveats:
- We need to identify some entities, as the FK in one domain will not correspond to the FK in the other. E.g. if AS 1234 is part of ISD with PK 3, we need to read its ISD id, find it in the new DB domain, and use its PK. Identification will be done as follows:
  - ISDs: identified by ISD id
  - ASes: identified by AS id
  - Hosts: by public IP address (if needed)
  - Border Router: per AS, then by internal port
  - Interfaces: per border router, then by interface number / ID
  - Attachment Point: per AS, then assume unique AP
- We need to keep the same TRCs for the ISDs, and the same keys for the ASes.
- We need to have the same DH and certificate for the VPN access *(do we?)*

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
- Create a manage.py command or a migration.
- Load the old data graph
- Create ISDs
- Create ASes (user=admin)
- With the topology per AS we can create all hosts, services, border routers and interfaces (+ links)
- Create an attachment point for the 4 ASes we have now (hardcoded list?), insert DH parameters + certificates

