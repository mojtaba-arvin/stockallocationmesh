# StockAllocationMesh — historical traceability only

**Disposition: MERGED** into [InventoryTransferForge](https://github.com/mojtaba-arvin/inventorytransferforge). This repository is not a separate product.

The repository is retained solely because the portfolio-wide 133-repository authorization created this GitHub destination. The historical inventory-allocation requirements previously tracked as AIIF RFS #061 were republished as current RFS #010 and consolidated into the canonical InventoryTransferForge project.

## Canonical product ownership

- **Canonical repository:** [mojtaba-arvin/inventorytransferforge](https://github.com/mojtaba-arvin/inventorytransferforge)
- **Current source:** AIIF RFS #010.
- **Historical source:** AIIF RFS #061, preserved for traceability only.
- **Product scope:** multi-echelon inventory allocation and inter-warehouse transfer decisions across factories, central warehouses, and regional warehouses.
- **Portfolio disposition:** MERGE. This repository is not an adopter or independent implementation.

InventoryTransferForge owns the requirements for factory/warehouse network balancing, demand assumptions, shortage/surplus detection, replenishment and transfer recommendations, service-level impact, economic ranking, data rights, pilot evidence, and acceptance criteria.

## Explicit non-scope

Do not implement a parallel inventory-allocation engine, optimizer, service, package, API, roadmap, or customer workflow here. Do not fork the canonical backlog or acceptance criteria. Any future source clarification belongs in the private portfolio source record and must be reconciled into InventoryTransferForge.

This repository contains no product functionality and makes no claims about allocation quality, cost savings, service levels, or operational outcomes.

## Repository provenance

The repository includes a shared engineering baseline inherited from the GitHub Repository Bootstrap template. That baseline is repository scaffolding only; it is not a StockAllocationMesh product. Keep product requirements, implementation, and acceptance in the canonical InventoryTransferForge repository.
