AeroSphere HVAC Design & Project Studio 🌌

AeroSphere HVAC Studio is an all-in-one, high-performance desktop and web suite designed for mechanical engineers, estimators, and contractors. It integrates complex thermal calculation engines, high-fidelity drafting layout tools, weighted supplier evaluation matrices, and full constructability auditing workflows into a single application.

🚀 Key Modules & Capabilities

🌡️ Heat Loads & Ventilation Workspace: Real-time sensible/latent heat calculations modeled strictly to ASHRAE standards, featuring dynamic multi-variable updates and graphic visualizations.

📐 Ductulator & Pipe Sizer: Multi-method fluid dynamics engines (using Equal Friction for ducting and Hazen-Williams for hydronic pipe networks).

🎨 Interactive CAD Drafting Floorplan Canvas: 2D blueprint workspace with snap-to-grid controls, automated CAD takeoff synchronization, and dynamic symbol dropping (AHUs, diffusers, lines).

📋 Automatic Bill of Quantities (BoQ) & Takeoff: Translates layout vectors instantly into physical material weights, pricing, and labor premiums.

⚖️ Weighted Supplier Bid Assessment Matrix: Advanced algorithmic decision engine that normalizes and scores bids across commercial pricing, system efficiency, warranty, and lead times.

📝 Automated RFI, Variations & O&M Manual Portal: Professional markup code block compilation engine for instantaneous project office exports.

💻 Standalone Desktop App Setup

You can run AeroSphere HVAC Studio locally as a lightweight desktop application utilizing Electron.

Prerequisites

You need Node.js installed on your computer.

Quick Start Guide

Clone the Repository

git clone https://github.com/YOUR_USERNAME/aerosphere-hvac-studio.git
cd aerosphere-hvac-studio


Install Dependencies

npm install


Launch the Application

npm start


Build Native Installers (.exe, .dmg, .deb)

npm run dist


🛠️ Architecture & Core Dependencies

The desktop software runs in a secure sandbox utilizing:

Core Shell: Electron (HTML5, JavaScript, Node.js integration)

Math & Layout Engine: Tailwind CSS, Google Fonts, Material Icons

Visual Analytics: Chart.js, D3.js (highly optimized formatting)

Data Persistence: Offline JSON exports & local cache state engine

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.