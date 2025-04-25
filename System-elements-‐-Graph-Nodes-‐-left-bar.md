### **Left Panel Description**

The **left panel** in AxenAPI serves as a hierarchical and organized list of all components within the system. It complements the **topology graph** by providing a text-based, structured view of services, topics, events, and other elements. The left panel is particularly useful for navigating large systems, managing individual components, and performing actions like editing or deleting.

---

### **1. Purpose of the Left Panel**
The left panel provides:
- A **clear overview** of all components in the system.
- A way to **quickly locate** specific nodes without relying solely on the topology graph.
- Access to **context menus** for performing actions (e.g., editing, deleting) on components.
- A synchronized view with the topology graph, ensuring consistency between the two representations.

---

### **2. Structure of the Left Panel**

#### **(a) Sections**
The left panel is typically divided into collapsible sections, each representing a category of components:
- **Services**:
  - Lists all services in the system.
  - Each service entry includes its name and optionally its type or metadata.
- **Topics**:
  - Lists all topics in the system.
  - Topics may include additional details, such as their broker type (e.g., Apache Kafka, RabbitMQ).
- **Events**:
  - Lists all events associated with services or topics.
  - Events may be grouped under their respective parent components (e.g., a topic or service).

#### **(b) Hierarchy**
Components are displayed in a **hierarchical structure**, which helps users understand relationships:
- Services may be expanded to show related topics or events.
- Topics may be expanded to show associated events or connections.
- Brokers may be listed separately or grouped under topics they serve.

---

### **3. Key Features of the Left Panel**

#### **(a) Component List**
- **Purpose**: Displays all components in a clear, scrollable list.
- **Behavior**:
  - Clicking on a component highlights the corresponding node in the topology graph.
  - Selecting a component updates the **right information panel** with detailed information.

#### **(b) Context Menu**
- **Access**: Right-clicking on any component opens a context menu.
- **Options**:
  - **Edit**: Opens a form to modify the component's properties (e.g., rename, change type).
  - **Delete**: Removes the component from the system (after confirmation).
  - **View Details**: Opens the right information panel with more details.

#### **(c) Search/Filter**
- **Purpose**: Allows users to quickly find specific components.
- **Behavior**:
  - A search bar at the top of the left panel filters the list based on keywords (e.g., component names, tags).
  - Filtering can also be done globally via the **top toolbar** (e.g., by tag).

#### **(d) Collapsible Sections**
- **Purpose**: Helps organize components into manageable groups.
- **Behavior**:
  - Users can collapse or expand sections (e.g., "Services," "Topics") to focus on specific categories.
  - Collapsing a section hides its child components but retains them in the system.

---

### **4. Interactions with the Left Panel**

#### **(a) Navigation**
- Clicking on a component in the left panel:
  - Highlights the corresponding node in the topology graph.
  - Updates the right information panel with details about the selected component.

#### **(b) Editing**
- Right-clicking a component and selecting "Edit":
  - Opens a form to modify the component's properties (e.g., name, type, link).
- Double-clicking a service or topic name:
  - Allows inline renaming directly in the left panel.

#### **(c) Adding Components**
- Buttons in the **top toolbar** (e.g., "Service," "Topic") add new components, which immediately appear in the left panel.

#### **(d) Deleting Components**
- Right-clicking a component and selecting "Delete":
  - Removes the component from both the left panel and the topology graph.
- Confirmation dialogs ensure accidental deletions are avoided.

---

### **5. Synchronization with the Topology Graph**
The left panel is tightly integrated with the topology graph:
- **Highlighting**:
  - Selecting a component in the left panel highlights the corresponding node in the graph.
  - Conversely, clicking a node in the graph selects it in the left panel.
- **Dynamic Updates**:
  - Changes made in the left panel (e.g., renaming, adding, deleting) are reflected in real-time in the topology graph, and vice versa.

---

### **6. Example Workflow Using the Left Panel**

1. **Navigate the System**:
   - Use the left panel to locate a specific service or topic.
   - Expand sections to view child components (e.g., events under a topic).

2. **Edit a Component**:
   - Right-click a component in the left panel and select "Edit."
   - Modify its properties (e.g., name, type) in the form that appears.

3. **Filter Components**:
   - Use the search bar at the top of the left panel to filter components by name or tag.
   - Alternatively, use the global filter in the top toolbar to narrow down the view.

4. **Add a New Component**:
   - Click the appropriate button in the top toolbar (e.g., "Service" or "Topic").
   - The new component appears in the left panel and is automatically added to the topology graph.

5. **Delete a Component**:
   - Right-click a component in the left panel and select "Delete."
   - Confirm the action to remove the component from both the left panel and the topology graph.

---

### **7. Benefits of the Left Panel**
- **Efficient Navigation**: Provides a structured, text-based view of all components, making it easy to locate specific items.
- **Ease of Management**: Simplifies tasks like editing, deleting, and filtering components.
- **Consistency**: Ensures synchronization between the left panel and the topology graph, reducing confusion.
- **Scalability**: Handles large systems by organizing components into collapsible sections and supporting search/filter functionality.

The **left panel** is an essential part of AxenAPI's user interface, offering a complementary view to the topology graph. Its combination of hierarchical organization, quick access to actions, and seamless integration with the rest of the UI makes it a powerful tool for managing distributed system architectures.