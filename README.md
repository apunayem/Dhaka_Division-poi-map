# Interactive POI Visualization: Dhaka Division 
<img width="1798" height="915" alt="image" src="https://github.com/user-attachments/assets/24d24843-5c96-47d9-8fef-506f33d2b2c7" />

Project Overview:
This project utilizes OpenStreetMap (OSM) data and Python's geospatial libraries to create an interactive map of key Points of Interest (POI) across Budapest, Hungary. The map allows users to dynamically explore the distribution of different amenity categories within the city boundary.
Features:
Data Sourcing: Efficiently downloads complex polygon and point data for a large metropolitan area using the OSM Overpass API via osmnx.
Geospatial Processing: Converts heterogeneous geometries (polygons, lines) into consistent centroid points for accurate visualization.
Interactive Map: Generates a stunning interactive web map using Folium, featuring a dark theme for visual contrast.
Layer Control: Includes a functional Layer Control panel allowing users to toggle visibility for different POI categories.

Data & Methodology: 
Category         OpenStreetMap Tag                                          Color                     Count (Example)

Pubs             amenity=pub                                                Orange (#ff9933)               654
Sports           leisure=gym, sports_centre                                 Cyan (#44e0ff)                 412
Healthcare       amenity=hospital, clinic, doctors, pharmacy                Red (#ff4444)                  1550

Note: The number of features will vary based on the last time OpenStreetMap data was updated.View the ProjectThe final, interactive map is hosted on GitHub Pages and can be viewed live in any web browser:👉 Link to Live Interactive MapTechnical StackComponentLibrary/ToolPurposeLanguagePython 3.xCore programming language.Data DownloadosmnxQueries and downloads OpenStreetMap data.Data HandlinggeopandasManages geospatial data structures (GeoDataFrames).VisualizationfoliumCreates the final interactive Leaflet.js map.HostingGitHub Pages / Google SitesPublicly hosts the output HTML file.Setup and InstallationTo replicate this project locally, you will need a Python environment (preferably Anaconda/Miniconda) and the required packages.Clone the Repository:Bashgit clone https://github.com/your-username/Dhaka_Division-poi-map.git
cd Dhaka_Division-poi-map
Install Dependencies:Bashconda install -c conda-forge osmnx geopandas folium
Run the Notebook:Open the Jupyter Notebook file (e.g., poi_visualization.ipynb) and run all cells.ContactAuthor: [Your Name]GitHub: [@your-username]Portfolio: [Link to your portfolio website]
