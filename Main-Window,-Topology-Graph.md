### **Main Window Description: Topology Graph by Specifications**

The **main window** of AxenAPI is the central workspace where users interact with the system's topology graph. This graph is dynamically generated based on the specifications provided (either imported or manually created). It serves as a visual representation of the distributed system architecture, including services, topics, events, and their relationships. Below is a detailed description of the main window and its key components.

---

### **1. Topology Graph Overview**
The topology graph is the primary feature of the main window. It provides a **node-and-edge visualization** of the system architecture:
- **Nodes**: Represent components such as services, topics, and brokers.
- **Edges**: Represent connections or interactions between components (e.g., message production/consumption).

#### **Key Features of the Topology Graph:**
- **Interactive Nodes**:
  - Nodes can be clicked, double-clicked, or right-clicked for various actions (e.g., editing, viewing details, or opening context menus).
  - Node icons vary depending on the type of component (e.g., different icons for Apache Kafka, RabbitMQ, etc.).
- **Dynamic Updates**:
  - Changes made to components (e.g., renaming, adding links) are reflected in real-time in the graph.
- **Zoom and Pan**:
  - Users can zoom in/out or pan across the graph to focus on specific areas.
- **Filters**:
  - Nodes can be filtered by tags to display only relevant components.

---

### **2. Layout and Structure of the Main Window**
The main window is divided into several functional sections:

#### **(a) Top Toolbar**
- **Purpose**: Provides quick access to essential actions.
- **Elements**:
  - **Filter**: A dropdown/select field to filter nodes by tags.
  - **Add Buttons**:
    - **Service**: Opens a form to create a new service.
    - **Topic**: Opens a form to create a new topic.
    - **Event**: Opens a form to create a new event.
    - **HTTP**: Adds an HTTP-based node.
    - **Link**: Creates a connection between two nodes.
    - **Import**: Imports system specifications from a file.
    - **Delete**: Deletes the selected node or connection.
- **Behavior**:
  - All buttons are always enabled, regardless of whether any node is selected.

#### **(b) Left Panel**
- **Purpose**: Displays a hierarchical list of all components in the system.
- **Elements**:
  - **Service List**: Shows all services in the system.
  - **Topic List**: Shows all topics in the system.
  - **Event List**: Shows all events in the system.
- **Interactions**:
  - Users can right-click on items in the left panel to access context menus (e.g., "Edit," "Delete").
  - Selecting an item highlights the corresponding node in the topology graph.

#### **(c) Central Graph Area**
- **Purpose**: Displays the topology graph.
- **Features**:
  - **Node Labels**: Each node displays its name and type (e.g., "Service1," "TopicA").
  - **Icons**: Nodes have unique icons based on their type (e.g., service, topic, broker).
  - **Connections**: Arrows indicate the direction of interactions (e.g., one-way or bidirectional communication).
- **Interactions**:
  - Double-clicking a node opens the **information panel** or allows inline editing (e.g., renaming).
  - Right-clicking a node opens a **context menu** with options like "Edit" or "Delete."

#### **(d) Right Information Panel**
- **Purpose**: Displays detailed information about the selected node.
- **Elements**:
  - **Basic Information**: Name, type, and other properties of the selected component.
  - **Connections**: Lists all incoming and outgoing connections for the node.
  - **Actions**: Buttons to edit or delete the selected component.
- **Behavior**:
  - The panel updates dynamically when a new node is selected in the graph or left panel.

#### **(e) Bottom Status Bar (Optional)**
- **Purpose**: Displays status messages or notifications (e.g., "Changes saved successfully").
- **Behavior**:
  - Provides feedback after user actions (e.g., saving changes, importing/exporting files).

---

### **3. Key Interactions with the Topology Graph**

#### **(a) Adding Components**
- Users can add new components (services, topics, events) via the **top toolbar** or **left panel**.
- New nodes appear in the graph and are automatically connected if required.

#### **(b) Editing Components**
- **Inline Editing**: Double-clicking a node's name allows users to rename it directly.
- **Context Menu**: Right-clicking a node opens options like "Edit" or "Delete."
- **Information Panel**: Detailed editing can be performed through the right panel.

#### **(c) Filtering and Searching**
- The **filter** dropdown in the top toolbar allows users to narrow down the displayed nodes by tags.
- Clearing the filter resets the view to show all components.

#### **(d) Managing Connections**
- The **Link** button in the top toolbar creates connections between nodes.
- Clicking on a connection displays its properties (e.g., type of interaction).

#### **(e) Exporting and Importing**
- The **Import** button allows users to load system specifications from a file.
- The **Export** button generates printable formats (e.g., DOC, PDF) for documentation.

---

### **4. Visual Cues and Design Elements**

- **Node Icons**:
  - Different icons represent different types of components (e.g., gears for services, envelopes for topics).
  - Broker-specific icons indicate the type of broker (e.g., Apache Kafka, RabbitMQ).

- **Arrow Directions**:
  - Single-headed arrows indicate one-way communication.
  - Double-headed arrows indicate bidirectional communication.

- **Colors**:
  - Colors may be used to differentiate between component types or highlight filtered nodes.

---

### **5. Example Workflow**
1. **Import Specifications**:
   - Use the **Import** button to load a JSON or YAML file containing system specifications.
2. **Visualize the System**:
   - View the topology graph with services, topics, and connections.
3. **Edit Components**:
   - Double-click a node to rename it or use the context menu to edit its properties.
4. **Filter and Focus**:
   - Use the **Filter** dropdown to display only nodes with specific tags.
5. **Export Documentation**:
   - Generate a DOC or PDF file for sharing with stakeholders.

---

### **6. Benefits of the Topology Graph**
- **Clarity**: Simplifies understanding of complex systems by visually representing relationships.
- **Efficiency**: Enables quick navigation, editing, and management of components.
- **Flexibility**: Supports various types of brokers and customizable configurations.
- **Documentation**: Facilitates the creation of professional, human-readable documentation.

The **main window** of AxenAPI is designed to provide a seamless and intuitive experience for users managing distributed system architectures. Its combination of interactive tools, clear visualizations, and robust functionality makes it an invaluable resource for architects, developers, and analysts alike.