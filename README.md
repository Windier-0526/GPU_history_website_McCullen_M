# GPU_history_website_McCullen_M
This is the Repository for a website showing the history of all GPU's (Graphical Processing Unit)

__**this is a work in progress**__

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
  
**Posible additions**

  __**Computer Part History Website**__
  - Do a CPU history history within this program
  - Do a RAM history history within this program
  - Do a Motherboard history within this program
  - Do a SSD/HDD/NVMe history within this program
  - Do a bottleneck calculator within the website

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

**Json Database format**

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

