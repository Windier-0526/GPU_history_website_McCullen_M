# GPU_history_website_McCullen_M
This is the Repository for a website showing the history of all GPU's (Graphical Processing Unit)

_**this is a work in progress**_

**IMPORTANT** ---- AMD/Nvidia WORKSTATION GPUS NEEDED (different Json file)

**To-Do**

- Add HTML pages:
    - Homepage
    - Information pages about each brand
    - Information pages about each 'big' GPU's jumps
- add CSS pages to each HTML page
- Allow users to go to the genuine Display Drivers (if applicable) from the website
- test page layout using Local Host (LocalHost:8000)
- add personalisation:
    - Login / Sign in
    - User Colection (through picking a specific GPU from the database)
- Added Sub-Branded GPU's (e.g. Asus, MSI, ect.)

------------------------------------------------------------------------------

_**Computer Part History Website**_
- Do a CPU history history within this program
- Do a RAM history history within this program
- Do a Motherboard history within this program
- Do a SSD/HDD/NVMe history within this program
- Do a PSU history within this program
- Do a PCPartPicker within this program
- Do a bottleneck calculator within the website

------------------------------------------------------------------------------

**Brands:**

- 3dfx Interactive
- 3dlabs
- Alliance Semiconductor
- AMD
- Appian Technology
- ARK Logic
- ArtX
- ATI Technologies
- Avance Logic
- BitBoys
- Chips and Technologies
- Chromatic Research
- Cirrus Logic
- Commodore
- Genoa Systems
- Glenfly
- Headland Technology
- Hitachi
- IBM
- Innosilicon
- Intel
- Integrated Information Technology
- Macronix
- Matrox
- Media Vision
- Moore Threads
- NEC
- Neo Magic
- Number Nine Visual Technology
- Nvidia
- Oak Technology
- OPTi
- Paradise Systems (Western Digital)
- PowerVR
- Real3D
- Rendition
- S3-Graphics (SGI)
- SiS (Silicon Intergrated Systems)
- Texas Intruments (TI)
- Trident Microsystems
- Tseng Labs
- Weitek
- XGI
- Zhaoxin

each brand gets its own _GPU_Database so then the user can filter / chose which one they want 

**CODE**

HTML, CSS -- presentation

JavaScript -- prosessing

Json -- Databases

_**Json Database format**_

**GPU**

 {
 
    "id": "paradise-wd-wd90c20",
    
    "brand": "Paradise Systems (Western Digital)",
    
    "name": "WD90C20",
    
    "chipset": "WD90C20",
    
    "releaseYear": 1990,
    
    "bus": ["ISA 16-bit"],
    
    "vram": "256 KB - 512 KB DRAM",
    
    "coreClockMHz": null,
    
    "status": "Discontinued",
    
    "notes": "Low-power portable VGA controller supporting monochrome and color LCD panels alongside simultaneous CRT output for early 286/386 notebooks."
    
  }

**CPU**
{

  "id": "amd-ryzen-7-5800x3d",
  
  "brand": "AMD",
  
  "name": "Ryzen 7 5800X3D",
  
  "architecture": "Zen 3 (Vermeer)",
  
  "releaseYear": 2022,
  
  "socket": "AM4",
  
  "cores": 8,
  
  "threads": 16,
  
  "baseClockGHz": 3.4,
  
  "boostClockGHz": 4.5,
  
  "cache": "96 MB L3",
  
  "tdpWatts": 105,
  
  "status": "Discontinued",
  
  "notes": "First consumer desktop processor featuring AMD 3D V-Cache technology, significantly boosting gaming performance on the AM4 platform."
  
}

**RAM**
{
  "id": "corsair-vengeance-lpx-16gb-ddr4-3200",
  
  "brand": "Corsair",
  
  "name": "Vengeance LPX 16GB (2x8GB)",
  
  "memoryType": "DDR4",
  
  "releaseYear": 2015,
  
  "formFactor": "DIMM 288-pin",
  
  "capacityGB": 16,
  
  "speedMTs": 3200,
  
  "casLatency": "CL16",
  
  "voltage": 1.35,
  
  "status": "Active",
  
  "notes": "Low-profile aluminum heatspreader memory kit designed for high-performance overclocking and clearance with large air coolers."
  
}

**PSU**
{

  "id": "seasonic-focus-gx-750",
  
  "brand": "Seasonic",
  
  "name": "FOCUS GX-750",
  
  "platform": "Seasonic Focus",
  
  "releaseYear": 2019,
  
  "formFactor": "ATX",
  
  "wattage": 750,
  
  "efficiencyRating": "80 PLUS Gold",
  
  "modularity": "Fully Modular",
  
  "status": "Active",
  
  "notes": "Compact 140mm depth power supply featuring hybrid silent fan control and full modularity for mainstream to high-end builds."
  
}

**Motherboard**
{

  "id": "asus-rog-strix-b550-f-gaming",
  
  "brand": "ASUS",
  
  "name": "ROG Strix B550-F Gaming",
  
  "chipset": "AMD B550",
  
  "releaseYear": 2020,
  
  "formFactor": "ATX",
  
  "socket": "AM4",
  
  "memoryType": "DDR4",
  
  "maxMemoryGB": 128,
  
  "expansionSlots": ["PCIe 4.0 x16", "PCIe 3.0 x16", "PCIe 3.0 x1"],
  
  "status": "Discontinued",
  
  "notes": "Mid-range AM4 motherboard offering PCIe 4.0 support for the primary GPU and M.2 slot alongside robust VRM cooling."
  
}

**HDD/SSD/NVMe**
{

  "id": "samsung-970-evo-plus-1tb",
  
  "brand": "Samsung",
  
  "name": "970 EVO Plus 1TB",
  
  "controller": "Samsung Phoenix",
  
  "storageType": "NVMe SSD",
  
  "releaseYear": 2019,
  
  "formFactor": "M.2 2280",
  
  "interface": ["PCIe 3.0 x4", "NVMe 1.3"],
  
  "capacityGB": 1000,
  
  "cache": "1 GB LPDDR4 DRAM",
  
  "readSpeedMBs": 3500,
  
  "writeSpeedMBs": 3300,
  
  "status": "Discontinued",
  
  "notes": "High-end consumer PCIe 3.0 NVMe drive utilizing 96-layer V-NAND and a dedicated DRAM cache for sustained write workloads."
  
}
