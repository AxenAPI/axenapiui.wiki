### **Ways to Edit Topology in AxenAPI**

Editing the topology in AxenAPI involves modifying the structure and properties of components (services, topics, events, brokers) and their relationships within the system. The platform provides multiple intuitive methods for users to interact with and modify the topology graph. Below is a detailed description of the various ways to edit the topology.

The topology of services can be exported as a pack of OpenAPI specification of service (which contains all contracts of service)

---

### **1. Editing via the Topology Graph**
The **topology graph** is the primary interface for visualizing and editing the system architecture. It allows users to interact directly with nodes and connections.

#### **(a) Inline Renaming**
- **Action**: Double-click on a node's name in the graph.
- **Behavior**:
  - The node's name becomes editable.
  - Users can type a new name and press **Enter** or click outside the field to save changes.
- **Validation**:
  - Names must be unique within the system.
  - Errors are displayed if the name is invalid (e.g., duplicate or too long).

#### **(b) Context Menu**
- **Access**: Right-click on a node or connection in the graph.
- **Options**:
  - **Edit**: Opens a form to modify the component's properties (e.g., name, type, tags).
  - **Delete**: Removes the selected node or connection from the topology.
  - **View Details**: Displays detailed information about the node in the right panel.
  - **Add Connection**: Creates a new link between the selected node and another node.

#### **(c) Drag-and-Drop**
- **Action**: Drag nodes to reposition them within the graph.
- **Behavior**:
  - Connections (edges) dynamically adjust to follow the new positions of the nodes.
  - This feature helps users organize the graph for better clarity.

#### **(d) Adding Connections**
- **Action**: Use the **Link** button in the top toolbar or the context menu.
- **Steps**:
  1. Select the source node.
  2. Select the target node.
  3. Define the type of interaction (e.g., one-way or bidirectional communication).
- **Result**:
  - A new connection (arrow) is drawn between the two nodes.

---

### **2. Editing via the Left Panel**
The **left panel** provides a hierarchical list of all components, making it easy to locate and edit specific items.

#### **(a) Inline Renaming**
- **Action**: Double-click on a component's name in the left panel.
- **Behavior**:
  - The name becomes editable.
  - Changes are reflected in both the left panel and the topology graph.

#### **(b) Context Menu**
- **Access**: Right-click on a component in the left panel.
- **Options**:
  - **Edit**: Opens a form to modify the component's properties.
  - **Delete**: Removes the component from the system.
  - **View Details**: Highlights the corresponding node in the topology graph and updates the right panel.

#### **(c) Adding Components**
- **Action**: Use the buttons in the **top toolbar** (e.g., "Service," "Topic").
- **Behavior**:
  - A new component is added to the left panel and topology graph.
  - Users can immediately configure its properties.

---

### **3. Editing via the Right Information Panel**
The **right information panel** provides detailed information about the selected node and allows users to make precise edits.

#### **(a) Modifying Properties**
- **Action**: Select a node in the topology graph or left panel.
- **Behavior**:
  - The right panel displays the node's properties (e.g., name, type, tags, connections).
  - Users can edit fields directly in the panel.
- **Features**:
  - Real-time validation ensures that changes comply with system rules (e.g., unique names).
  - Buttons like "Save" or "Cancel" allow users to confirm or discard changes.

#### **(b) Managing Connections**
- **Action**: View and edit connections in the "Connections" section of the right panel.
- **Behavior**:
  - Users can add, remove, or modify links between components.
  - Changes are reflected in the topology graph.

---

### **4. Editing via Forms**
Forms are used to create or edit components in detail. They can be accessed through:
- The **top toolbar** (e.g., "Add Service," "Add Topic").
- The **context menu** (e.g., "Edit").
- The **right information panel**.

#### **(a) Creating a New Component**
- **Steps**:
  1. Click the appropriate button in the top toolbar (e.g., "Service," "Topic").
  2. Fill out the form with required details (e.g., name, type, tags).
  3. Save the form to add the component to the topology.
- **Validation**:
  - Mandatory fields (e.g., name, type) are enforced.
  - Error messages guide users to correct invalid inputs.

#### **(b) Editing an Existing Component**
- **Steps**:
  1. Open the edit form via the context menu or right panel.
  2. Modify the component's properties (e.g., rename, change type, update tags).
  3. Save the changes.
- **Behavior**:
  - Updates are reflected in both the topology graph and left panel.

---

### **5. Editing via Import/Export**
Users can bulk-edit the topology by importing or exporting specifications.

#### **(a) Importing Specifications**
- **Action**: Use the **Import** button in the top toolbar.
- **Behavior**:
  - Load a JSON or YAML file containing system specifications.
  - The topology graph and left panel are updated to reflect the imported data.
- **Use Case**:
  - Useful for migrating configurations or applying predefined templates.

#### **(b) Exporting Specifications**
- **Action**: Use the **Export** button in the top toolbar.
- **Behavior**:
  - Generate a file JSON, YAM containing the current topology in **OpenAPI Format**.
  - Exported files can be edited externally and re-imported later.
  - Export documentation of project as .Doc or .Pdf file
---

### **6. Editing Tags**
Tags are metadata labels used to organize and filter components. They can be edited via:
- The **edit form** for individual components.
- The **right information panel**.

#### **(a) Adding Tags**
- **Action**: Open the edit form or right panel for a component.
- **Behavior**:
  - Add new tags or select existing ones from a dropdown.
  - Tags are immediately applied to the component.

#### **(b) Removing Tags**
- **Action**: Remove tags from the edit form or right panel.
- **Behavior**:
  - Deleted tags no longer appear in the filtering options.

---

### **7. Deleting Components**
Deleting components is a critical operation that can be performed via:
- The **context menu** (right-click on a node or item in the left panel).
- The **right information panel**.

#### **(a) Single Deletion**
- **Action**: Right-click a component and select "Delete."
- **Behavior**:
  - The component is removed from both the topology graph and left panel.
  - Connections involving the deleted component are also removed.

#### **(b) Bulk Deletion**
- **Action**: Use filters or multiselect to delete multiple components at once.
- **Behavior**:
  - All selected components are removed simultaneously.

---

### **8. Undo/Redo Functionality**
AxenAPI may include an **undo/redo** feature to allow users to revert or reapply changes:
- **Undo**: Reverts the last action (e.g., renaming, deleting).
- **Redo**: Reapplies a reverted action.

---

### **Conclusion**
AxenAPI provides a variety of intuitive methods for editing the topology, ensuring flexibility and ease of use. Whether interacting directly with the graph, using the left panel, or working with forms and tags, users can efficiently manage and refine their system architecture. These editing capabilities empower users to maintain a clear, organized, and accurate representation of their distributed systems.