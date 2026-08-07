# video-search
#searching video based from pos
The project is called P O S Video Sync, though feel free to rename it. The description reads, a vendor-agnostic middleware application that links point of sale transaction data with security camera video, allowing users to search recorded video by transaction details, such as amount, item, or payment type, rather than just timestamp, built initially for gas stations and convenience stores.

Under status, it says, early architecture and planning phase, no code yet.

Under supported systems, it lists point of sale systems Verifone and Petrosoft as initial targets, and camera systems Hikvision and Dahua as initial targets, both supporting the Onvif standard.

Under architecture, it briefly states, a local edge device, likely a tablet, connects to existing point of sale and camera systems on-site. A synchronization engine matches transactions to video using timestamps, correcting for clock drift using N T P. A cloud backend on Microsoft Azure stores transaction metadata and video pointers in a Postgres database, while video itself remains on the client's existing storage and is fetched on demand.

Under tech stack, it lists Azure Database for Postgres, Azure command line interface, and Onvif for camera communication.

Under next steps, it says, define POS connector interfaces, prototype Onvif video retrieval, and design the clock drift synchronization logic.
