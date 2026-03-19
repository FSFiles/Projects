# Application Architecture

<cite>
**Referenced Files in This Document**
- [index.html](file://index.html)
- [Login.html](file://Login.html)
- [register.html](file://register.html)
- [2.png](file://Assests/2.png)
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

## Introduction
This document describes the architectural design of Depo Express Services, a single-page application (SPA) built as a multi-page static website with three primary pages: index.html (main hub), Login.html (authentication), and register.html (booking management). The application follows a client-side-only implementation model, leveraging Bootstrap 5.0.2 and Bootstrap Icons via CDN for responsive UI components and icons. It implements a modal pattern for service details, a carousel pattern for feature showcases, and a gradient-based design system. Cross-page data persistence is achieved through browser local storage.

## Project Structure
The project comprises three HTML pages and a shared assets directory containing branding images. The structure emphasizes simplicity and portability by avoiding server-side logic and relying on static resources and client-side JavaScript.

```mermaid
graph TB
subgraph "Static Web Pages"
IDX["index.html<br/>Main Hub"]
LGIN["Login.html<br/>Authentication"]
REG["register.html<br/>Booking Management"]
end
subgraph "Assets"
IMG["Assests/2.png<br/>Logo Image"]
end
IDX --> IMG
LGIN --> IMG
REG --> IMG
```

**Diagram sources**
- [index.html](file://index.html)
- [Login.html](file://Login.html)
- [register.html](file://register.html)
- [2.png](file://Assests/2.png)

**Section sources**
- [index.html](file://index.html)
- [Login.html](file://Login.html)
- [register.html](file://register.html)
- [2.png](file://Assests/2.png)

## Core Components
- Navigation Bar: Provides site branding, navigation links, and user profile dropdown with login action.
- Hero Section: Prominent welcome area with gradient styling and call-to-action.
- Services Section: Grid of service cards with hover effects and modal-triggering behavior.
- Service Detail Modal: Displays service-specific details and navigates to the booking form.
- Features Carousel: Rotating feature cards showcasing company benefits.
- Login Page: Minimalist login form styled with gradients and focus effects.
- Booking Form: Comprehensive form for customer details, service selection, payment method, and agreement acceptance.
- Success Overlay: Animated confirmation screen upon successful booking submission.

Key technical decisions:
- Client-side only implementation: No backend APIs or server-side rendering.
- Bootstrap 5.0.2: Used for responsive grid, components, and JavaScript plugins.
- Bootstrap Icons: Integrated via CDN for consistent iconography.
- CDN resource management: All third-party libraries loaded from jsDelivr CDN.
- Local storage: Used for cross-page data persistence between service selection and booking.

**Section sources**
- [index.html](file://index.html)
- [Login.html](file://Login.html)
- [register.html](file://register.html)

## Architecture Overview
The application follows a client-side SPA-like architecture with three distinct pages. Users navigate between pages via anchor links and internal navigation. The service selection flow uses a modal dialog to present details and then transitions to the booking form. Local storage persists the selected service across page boundaries.

```mermaid
graph TB
subgraph "User Journey"
HOME["index.html<br/>Services Grid + Modal"]
DETAIL["Service Detail Modal"]
BOOK["register.html<br/>Booking Form"]
CONFIRM["Success Overlay"]
end
subgraph "Persistence Layer"
LS["Browser Local Storage"]
end
HOME --> DETAIL
DETAIL --> BOOK
BOOK --> CONFIRM
HOME --> LS
LS --> BOOK
```

**Diagram sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

## Detailed Component Analysis

### Modal Pattern Implementation
The modal pattern is used to display service details when users click on service cards. The implementation includes:
- Trigger attributes on service cards to activate Bootstrap modal.
- Dynamic content population via JavaScript based on the selected service.
- Navigation to the booking form from the modal.

```mermaid
sequenceDiagram
participant U as "User"
participant S as "Service Card"
participant M as "Service Detail Modal"
participant LS as "Local Storage"
participant B as "register.html"
U->>S : Click service card
S->>M : Show modal with service details
S->>LS : Store selectedService
U->>M : Click "Proceed to Book"
M->>B : Navigate to booking form
B->>LS : Read selectedService
LS-->>B : Return stored service
B->>B : Pre-fill service field
```

**Diagram sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

**Section sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

### Carousel Pattern for Feature Showcase
The features carousel demonstrates a rotating set of benefit cards with indicators and navigation controls. The implementation uses Bootstrap’s carousel component with custom styling for icons and layout.

```mermaid
flowchart TD
Start(["Page Load"]) --> Init["Initialize Carousel"]
Init --> AutoSlide{"Auto Slide Enabled?"}
AutoSlide --> |Yes| NextItem["Advance to Next Item"]
AutoSlide --> |No| Wait["Wait for User Interaction"]
NextItem --> UpdateIndicators["Update Indicators"]
UpdateIndicators --> Wait
Wait --> UserAction{"User Action?"}
UserAction --> |Prev/Next| ChangeItem["Change Active Item"]
UserAction --> |Indicator Click| GoToItem["Go to Specific Item"]
ChangeItem --> UpdateIndicators
GoToItem --> UpdateIndicators
UpdateIndicators --> Wait
```

**Diagram sources**
- [index.html](file://index.html)

**Section sources**
- [index.html](file://index.html)

### Gradient Design System
The application employs a consistent gradient color scheme defined via CSS custom properties. Gradients are applied to:
- Navigation bar branding and hover states.
- Buttons and interactive elements.
- Hero section and footer backgrounds.
- Modal headers and form elements.

```mermaid
flowchart TD
Root["CSS Variables (--primary-color,<br/>--secondary-color)"] --> Nav["Navbar Elements"]
Root --> Buttons["Buttons & Links"]
Root --> Hero["Hero Section"]
Root --> Footer["Footer"]
Root --> Modals["Modal Headers"]
Root --> Forms["Form Elements"]
```

**Diagram sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

**Section sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

### Data Flow: Service Selection to Booking Completion
The end-to-end data flow captures user actions from service discovery to confirmation.

```mermaid
sequenceDiagram
participant U as "User"
participant H as "index.html"
participant M as "Service Detail Modal"
participant R as "register.html"
participant L as "Local Storage"
U->>H : Browse services
U->>H : Click service card
H->>M : Open modal with details
H->>L : Save selectedService
U->>M : Proceed to book
M->>R : Navigate to booking form
R->>L : Retrieve selectedService
L-->>R : Return service name
R->>R : Pre-fill service field
U->>R : Submit booking form
R->>R : Show success overlay
```

**Diagram sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

**Section sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

## Dependency Analysis
External dependencies are managed via CDN:
- Bootstrap 5.0.2 CSS and JS bundles.
- Bootstrap Icons via CDN.
- Local storage for cross-page persistence.

```mermaid
graph TB
subgraph "CDN Dependencies"
BS["Bootstrap 5.0.2 CSS/JS"]
BI["Bootstrap Icons"]
end
subgraph "Pages"
H["index.html"]
L["Login.html"]
R["register.html"]
end
BS --> H
BI --> H
BS --> L
BS --> R
BI --> R
```

**Diagram sources**
- [index.html](file://index.html)
- [Login.html](file://Login.html)
- [register.html](file://register.html)

**Section sources**
- [index.html](file://index.html)
- [Login.html](file://Login.html)
- [register.html](file://register.html)

## Performance Considerations
- CDN Hosting: Leveraging jsDelivr reduces latency and improves caching for Bootstrap and Icons.
- Static Assets: Minimal DOM manipulation and lightweight animations keep interactions smooth.
- Local Storage: Efficient cross-page data transfer without network overhead.
- Responsive Design: Bootstrap grid and utilities minimize custom CSS and reduce layout thrashing.

## Troubleshooting Guide
Common issues and resolutions:
- Modal Not Showing: Ensure Bootstrap JS bundle is loaded and modal triggers use correct data attributes.
- Service Not Prefilled: Verify local storage key name and confirm removal after reading.
- Carousel Not Working: Confirm Bootstrap carousel initialization and correct selector IDs.
- Icons Not Rendering: Check Bootstrap Icons CDN availability and correct icon class names.
- Navigation Links: Confirm anchor targets match section IDs and Bootstrap navigation toggles are functional.

**Section sources**
- [index.html](file://index.html)
- [register.html](file://register.html)

## Conclusion
Depo Express Services demonstrates a clean, client-side architecture that prioritizes simplicity and responsiveness. The three-page structure, combined with modal and carousel patterns, delivers an intuitive user experience. The gradient design system and Bootstrap-based components ensure visual consistency and cross-device compatibility. Local storage enables seamless transitions between pages, while CDN-hosted resources optimize loading performance.