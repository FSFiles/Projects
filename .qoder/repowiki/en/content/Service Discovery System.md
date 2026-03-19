# Service Discovery System

<cite>
**Referenced Files in This Document**
- [index.html](file://index.html)
- [register.html](file://register.html)
- [Login.html](file://Login.html)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document explains the service discovery system implemented in the Depo Express Services website. It focuses on the interactive service cards for Petrol Delivery, Bike Mechanics, Car Mechanics, and Ambulance Services. The system integrates Bootstrap Icons for visual representation, Bootstrap modals for detailed service information, and localStorage for cross-page data persistence. It also documents the JavaScript function responsible for service selection and modal updates, along with configuration options and relationships to navigation, booking, and user profile components.

## Project Structure
The service discovery system spans two primary pages:
- index.html: Contains the service cards, modal, and the JavaScript function that manages service selection and modal content.
- register.html: Handles the booking form and pre-fills the selected service from localStorage, enabling seamless navigation from service discovery to booking.

```mermaid
graph TB
Index["index.html<br/>Service Cards + Modal + setService()"] --> Register["register.html<br/>Booking Form + localStorage"]
Login["Login.html<br/>Authentication Page"] --> Register
Index --> Login
```

**Diagram sources**
- [index.html:278-346](file://index.html#L278-L346)
- [register.html:276-448](file://register.html#L276-L448)
- [Login.html:1-103](file://Login.html#L1-L103)

**Section sources**
- [index.html:278-346](file://index.html#L278-L346)
- [register.html:276-448](file://register.html#L276-L448)
- [Login.html:1-103](file://Login.html#L1-L103)

## Core Components
- Service Cards: Four interactive cards representing Petrol Delivery, Bike Mechanics, Car Mechanics, and Ambulance Services. Each card displays a Bootstrap Icon, a title, a short description, and a “Book Now” button. Cards are clickable and trigger a modal with detailed information.
- Modal: A Bootstrap modal that dynamically updates its title and description based on the selected service and provides a link to the booking page.
- JavaScript Function setService(): Updates modal content and persists the selected service in localStorage for later retrieval on the booking page.
- Booking Page Integration: The registration/booking page reads the stored service from localStorage and pre-fills the service selection field.

Key implementation references:
- Service cards and modal structure: [index.html:278-346](file://index.html#L278-L346)
- setService() function: [index.html:436-448](file://index.html#L436-L448)
- localStorage integration on booking page: [register.html:415-422](file://register.html#L415-L422)

**Section sources**
- [index.html:278-346](file://index.html#L278-L346)
- [index.html:436-448](file://index.html#L436-L448)
- [register.html:415-422](file://register.html#L415-L422)

## Architecture Overview
The service discovery system follows a simple, client-side flow:
- Users browse service cards on the home page.
- Clicking a card triggers the modal with dynamic content.
- Proceeding to book navigates to the registration page, which reads the stored service and pre-fills the form.

```mermaid
sequenceDiagram
participant User as "User"
participant Index as "index.html"
participant Modal as "Service Modal"
participant Storage as "localStorage"
participant Register as "register.html"
User->>Index : Click service card
Index->>Storage : setItem("selectedService", serviceName)
Index->>Modal : Update title and description
User->>Modal : Click "Proceed to Book"
Modal->>Register : Navigate to register.html
Register->>Storage : getItem("selectedService")
Register->>Register : Pre-fill service select
Register->>User : Show filled form
```

**Diagram sources**
- [index.html:286-325](file://index.html#L286-L325)
- [index.html:436-448](file://index.html#L436-L448)
- [register.html:415-422](file://register.html#L415-L422)

## Detailed Component Analysis

### Service Cards
Each service card is structured as a Bootstrap-styled container with:
- A circular icon area using a Bootstrap Icon.
- A heading for the service name.
- A brief description.
- A “Book Now” button that links to the booking page.

Hover effects:
- Cards lift and cast a larger shadow on hover.
- Buttons animate with gradient backgrounds and elevation.

Trigger mechanism:
- Each card sets Bootstrap’s data attributes to open the modal and invokes setService() with the service name.

Icon integration:
- Icons are drawn from Bootstrap Icons and embedded inside the service-icon container.

References:
- Card containers and icons: [index.html:286-325](file://index.html#L286-L325)
- Hover styles: [index.html:108-157](file://index.html#L108-L157)

```mermaid
classDiagram
class ServiceCard {
+icon : "Bootstrap Icon"
+title : "Service Name"
+description : "Short description"
+bookButton : "Link to booking"
+hoverEffect()
+clickHandler()
}
class Modal {
+title : "Dynamic title"
+description : "Dynamic description"
+proceedButton : "Link to register.html"
}
ServiceCard --> Modal : "opens on click"
```

**Diagram sources**
- [index.html:286-325](file://index.html#L286-L325)
- [index.html:330-346](file://index.html#L330-L346)

**Section sources**
- [index.html:286-325](file://index.html#L286-L325)
- [index.html:108-157](file://index.html#L108-L157)

### Modal-Based Details Display
The modal presents:
- A header with a dynamic title reflecting the selected service.
- A body with a dynamic description tailored to the service.
- A “Proceed to Book” button linking to the registration page.

References:
- Modal structure: [index.html:330-346](file://index.html#L330-L346)

```mermaid
flowchart TD
Start(["Open Service Card"]) --> SetTitle["Set Modal Title"]
SetTitle --> SetDesc["Set Modal Description"]
SetDesc --> ShowModal["Show Modal"]
ShowModal --> Proceed["Click 'Proceed to Book'"]
Proceed --> Navigate["Navigate to register.html"]
```

**Diagram sources**
- [index.html:330-346](file://index.html#L330-L346)

**Section sources**
- [index.html:330-346](file://index.html#L330-L346)

### JavaScript Function setService()
Responsibilities:
- Update the modal title with the clicked service name.
- Select and display the corresponding description from a predefined map.
- Persist the selected service in localStorage under the key "selectedService".

Behavior:
- Called on each service card click.
- Uses DOM APIs to update the modal title and description.
- Stores data in localStorage for cross-page retrieval.

References:
- Function definition and logic: [index.html:436-448](file://index.html#L436-L448)

```mermaid
flowchart TD
Entry(["setService(serviceName)"]) --> UpdateTitle["Update modal title"]
UpdateTitle --> LookupDesc["Lookup description map"]
LookupDesc --> UpdateDesc["Update modal description"]
UpdateDesc --> Store["Store in localStorage"]
Store --> Exit(["End"])
```

**Diagram sources**
- [index.html:436-448](file://index.html#L436-L448)

**Section sources**
- [index.html:436-448](file://index.html#L436-L448)

### localStorage Integration for Cross-Page Persistence
On the booking page:
- On DOMContentLoaded, the page retrieves the stored service name from localStorage.
- If present, it pre-fills the service selection dropdown.
- Immediately removes the stored item to prevent stale data on subsequent visits.

References:
- Retrieval and pre-filling logic: [register.html:415-422](file://register.html#L415-L422)

```mermaid
sequenceDiagram
participant Register as "register.html"
participant Storage as "localStorage"
Register->>Storage : getItem("selectedService")
Storage-->>Register : "serviceName" or null
Register->>Register : If present, pre-fill service select
Register->>Storage : removeItem("selectedService")
```

**Diagram sources**
- [register.html:415-422](file://register.html#L415-L422)

**Section sources**
- [register.html:415-422](file://register.html#L415-L422)

### Configuration Options
- Service Descriptions: Each service has a dedicated description mapped to its name. These can be customized to reflect marketing copy or operational details.
- Icon Choices: Icons are chosen from Bootstrap Icons and placed inside the service-icon container. They visually represent the service category.
- Color Scheme Integration: The system uses CSS custom properties for primary and secondary colors, which are applied to gradients in cards, buttons, and modal headers.

References:
- Descriptions map: [index.html:438-444](file://index.html#L438-L444)
- Icon usage: [index.html:288-319](file://index.html#L288-L319)
- Color variables and gradients: [index.html:9-13](file://index.html#L9-L13), [index.html:160-168](file://index.html#L160-L168)

**Section sources**
- [index.html:438-444](file://index.html#L438-L444)
- [index.html:288-319](file://index.html#L288-L319)
- [index.html:9-13](file://index.html#L9-L13)
- [index.html:160-168](file://index.html#L160-L168)

### Relationships with Other Components
- Navigation: The Services dropdown in the navbar links to the services section on the homepage, guiding users to the service cards.
- Booking System: The “Proceed to Book” link navigates to the registration page, where the selected service is pre-filled from localStorage.
- User Profile: The profile dropdown in the navbar provides access to profile and settings, complementing the booking flow.

References:
- Services dropdown and navigation: [index.html:224-234](file://index.html#L224-L234)
- Proceed to Book link: [index.html:341](file://index.html#L341)
- Profile dropdown: [index.html:252-263](file://index.html#L252-L263)

**Section sources**
- [index.html:224-234](file://index.html#L224-L234)
- [index.html:341](file://index.html#L341)
- [index.html:252-263](file://index.html#L252-L263)

## Dependency Analysis
The service discovery system relies on:
- Bootstrap CSS and JS for modal behavior and responsive layout.
- Bootstrap Icons for visual representation.
- localStorage for cross-page data persistence.

```mermaid
graph TB
Index["index.html"] --> BootstrapCSS["Bootstrap CSS"]
Index --> BootstrapJS["Bootstrap JS"]
Index --> Icons["Bootstrap Icons"]
Index --> LocalStorage["localStorage"]
Register["register.html"] --> BootstrapCSS
Register --> BootstrapJS
Register --> LocalStorage
```

**Diagram sources**
- [index.html:7-8](file://index.html#L7-L8)
- [index.html:434](file://index.html#L434)
- [register.html:7](file://register.html#L7)
- [register.html:413](file://register.html#L413)

**Section sources**
- [index.html:7-8](file://index.html#L7-L8)
- [index.html:434](file://index.html#L434)
- [register.html:7](file://register.html#L7)
- [register.html:413](file://register.html#L413)

## Performance Considerations
- Minimal DOM Manipulation: setService() performs targeted updates to modal title and description, minimizing layout thrashing.
- Lightweight Storage: localStorage usage is minimal and occurs only on click and page load.
- Efficient Animations: Hover effects rely on CSS transitions, avoiding heavy JavaScript animations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Modal does not show service details:
  - Ensure the service card’s onclick handler calls setService() with the correct service name.
  - Verify the modal elements exist and IDs match the script’s selectors.
  - References: [index.html:286-325](file://index.html#L286-L325), [index.html:330-346](file://index.html#L330-L346), [index.html:436-448](file://index.html#L436-L448)
- Selected service not pre-filled on the booking page:
  - Confirm localStorage contains the key "selectedService".
  - Ensure the DOMContentLoaded event runs and the service select element exists.
  - References: [register.html:415-422](file://register.html#L415-L422)
- localStorage limitations:
  - localStorage is synchronous and shared per origin. Avoid storing large payloads.
  - Clear stale entries after use to prevent unexpected behavior on subsequent visits.
  - References: [index.html:447](file://index.html#L447), [register.html:420](file://register.html#L420)

**Section sources**
- [index.html:286-325](file://index.html#L286-L325)
- [index.html:330-346](file://index.html#L330-L346)
- [index.html:436-448](file://index.html#L436-L448)
- [register.html:415-422](file://register.html#L415-L422)

## Conclusion
The service discovery system provides an intuitive, visually appealing way for users to explore services, preview details in a modal, and seamlessly proceed to booking. Its design leverages Bootstrap components and localStorage to deliver a smooth, cross-page experience. The modular structure allows easy customization of icons, descriptions, and color themes while maintaining simplicity and performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices
- Example references for customization:
  - Service descriptions map: [index.html:438-444](file://index.html#L438-L444)
  - Icon placement: [index.html:288-319](file://index.html#L288-L319)
  - Modal header styling: [index.html:160-168](file://index.html#L160-L168)
  - Booking page pre-fill logic: [register.html:415-422](file://register.html#L415-L422)

**Section sources**
- [index.html:438-444](file://index.html#L438-L444)
- [index.html:288-319](file://index.html#L288-L319)
- [index.html:160-168](file://index.html#L160-L168)
- [register.html:415-422](file://register.html#L415-L422)