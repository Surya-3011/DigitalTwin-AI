DigitalTwin.ai


DigitalTwin.ai is a web-based control room for monitoring a vehicle assembly line. It gives a single view of the production line, machine status, production numbers, alerts, and other important metrics.


The project was built as a prototype for the Accenture Innovation Challenge 2026.


Live Demo


https://frontend-mauve-delta-37.vercel.app/


What it does




Shows the current state of the assembly line


Displays machine status and production data


Shows production and efficiency metrics


Displays alerts when something goes wrong


Helps identify machines that may be causing delays


Provides a dashboard for monitoring the complete production line


Supports simulation of different production situations




Tech Stack


Frontend




React


Tailwind CSS


JavaScript




Backend




Node.js / FastAPI


REST APIs


WebSockets for real-time updates




Data & Simulation




MQTT / OPC-UA


InfluxDB


Python


SimPy




Project Structure


DigitalTwin.ai/
│
├── frontend/       # Dashboard and UI
├── backend/        # APIs and server-side logic
├── simulation/     # Assembly line simulation
└── README.md



How the system works


Machines / Sensors
       ↓
 MQTT / OPC-UA
       ↓
 Data Processing
       ↓
 InfluxDB
       ↓
 Backend APIs
       ↓
 React Dashboard



The simulation module can also generate assembly-line data and different machine conditions, which can then be displayed on the dashboard.


Dashboard


The dashboard provides information such as:




Production count


Machine status


Line efficiency


Cycle time


Active alerts


Machine utilization


Production line state




Running the project locally


Clone the repository:


git clone <repository-url>
cd DigitalTwin.ai



Install frontend dependencies:


cd frontend
npm install



Start the frontend:


npm run dev



For the backend, move to the backend directory and install the required dependencies according to the backend setup.


Future Improvements


Some things that can be added to the current prototype:




AI-based failure prediction


Predictive maintenance


More detailed production analytics


Real PLC/industrial equipment integration


Better simulation scenarios


User authentication and access control


Mobile dashboard




Team


Built as a team project for the Accenture Innovation Challenge 2026.

