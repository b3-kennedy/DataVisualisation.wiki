### Technical Design Document: Earthquake Data Visualization Tool

#### 1. Introduction
   - Overview: 
      Our Unity 3D tool is designed to explore historical earthquakes in an interactive way. The 3D globe showcases seismic events through        
      distinctive red markers, each representing a past earthquake location. Users can freely navigate the globe, rotating it and zooming in for    
      closer examination. Using sliders, users can filter earthquakes by their magnitude and the specific year they occurred, enabling a more  
      focused exploration. The tool's user-friendly design ensures easy navigation and learning. It's an engaging way to comprehend the history and 
      impact of earthquakes.
   - Purpose: 

#### 2. Architecture Overview
   - **Unity 3D Environment**:
       - Description of Unity as the primary engine for development.
       - Components and features used within Unity for the visualization.

#### 3. Data Handling and Integration
   - **Data Source**:
       - Integration of earthquake data from reputable seismic monitoring institutions.

#### 4. User Interface Implementation
   - **Globe Visualization**:
       - Unity components used to create the 3D globe for representing geographical locations.
       - Implementation of red dots as markers for earthquake occurrences.
       - Interactivity setup for globe rotation and zoom functionalities.

   - **Pop-up Information Display**:
       - Design and implementation of the information panel displaying earthquake details upon user interaction with a specific earthquake marker.


#### 5. Technical Specifications
   - **Unity 3D Features Used**:
       - Description of Unity features and libraries utilized for 3D visualization.

   - **C# Scripting**:
       - DataReader.cs - Reads a csv file and parses the data so that it can be used within Unity. This script also handles the logic for instantiating 
             data points on the globe at the correct latitude and longitude of an earthquake and makes sure these dots have the correct data stored. 
             Furthermore the variables for the filters are stored here and a static reference to itself is used to make sure the 
             parameters of these filters can be accessed by every data point.
       - Data.cs - Used to store the parsed data. The DataReader class uses this class in an array to store all of the data.
       - DataHolder.cs - Each data point has this script attached. It contains all of the data for that specific data point. Filters are also checked and  
             applied using this script. Logic for adding information to the popup panels is also handled in this script.
       - Spin.cs - Takes the users' input and applies it to the globe to rotate it.
       - ZoomController.cs - Controls the zooming in functions.
       - PopUp.cs - Contains the logic for showing the popup panels, adding information to them and hiding them when a button is pressed.




#### 6. Development Workflow
   - **Development Stages**:
       - Breakdown of development phases (e.g., planning, prototyping, implementation, testing).
       - Description of version control, team collaboration, and development milestones.

#### 7. Testing Plan
   - **Functional Testing**:
       - Test cases for each feature: globe rotation, zoom, data markers, pop-up details, menu functionalities.
       - User interaction scenarios to ensure a smooth user experience.

#### 8. Future Improvements
   - **Enhancements**:
       - (future updates or improvements, like AR integration, enhanced visual effects, or additional data analysis tools.)

#### 9. Conclusion
   
