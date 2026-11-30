# FabricQ Integrate

Integration layer with ready connectors to state systems and enterprise infrastructure.

Part of [FabricQ](https://github.com/FabricQ-ERP/fabricq), an open-source ERP distribution built on the unmodified Odoo Community 19.0 core.

## Modules

| Module | Name | Scope | Status |
| --- | --- | --- | --- |
| `fabricq_connector_base` | Connector base | Common connector framework: endpoints, credentials vault references, job queue and audit log. | Planned |
| `fabricq_connector_vid_eds` | VID EDS | Submission and status tracking of reports to the State Revenue Service EDS. | Planned |
| `fabricq_connector_lv_registers` | Latvian registers | Enterprise Register, VAT payer register and State Land Service lookups. | Planned |
| `fabricq_connector_eaddress` | e-address | Official electronic correspondence through the Latvian e-address system. | Planned |
| `fabricq_connector_gis_scada` | GIS & SCADA | Network maps and operational events linked to assets, faults and work orders. | Planned |
| `fabricq_dwh_feed` | Data warehouse feed | Change-data feed of business objects into a data warehouse or lakehouse. | Planned |

Modules marked *Planned* have a manifest and description only and are set to `installable: False` until they are implemented and tested.

## Installation

1. Install Odoo Community 19.0 (official [odoo/odoo](https://github.com/odoo/odoo), branch `19.0`).
2. Add this repository to the Odoo `--addons-path`.
3. Install the modules from Apps.

## Licence

LGPL-3.0. Odoo is a trademark of Odoo S.A.; FabricQ is not affiliated with Odoo S.A.
