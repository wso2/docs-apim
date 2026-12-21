# Overview

Choreo API Manager enables you to expose and manage APIs across multiple gateway runtimes through a unified control plane. This single control plane model allows organizations to design, publish, govern, and secure APIs centrally, while deploying them to gateway runtimes that best align with their infrastructure, compliance, and operational needs.

With this capability, you can seamlessly work with different gateway types without compromising on governance, visibility, or lifecycle control.

Supported gateway types include:

- **Platform Gateway** – A lightweight gateway distribution that connects a self-hosted runtime to the API Manager Control Plane for centrally managed hybrid deployments.
- **Classic Gateway (Universal)** – The traditional Choreo API Manager gateway runtime with Synapse-based mediation and gateway capabilities.
- **Third-Party Gateways** – Integration with supported external gateways, enabling centralized management of APIs deployed across heterogeneous environments.

---

## Choreo Gateways

Choreo Gateways provide self-hosted runtimes that allow you to deploy APIs within your own infrastructure while maintaining centralized control from the API Manager control plane.

The **Platform Gateway** is designed for the Choreo API Platform experience. It is a runtime that is registered from the Admin Portal, making it suitable for hybrid deployments where the runtime remains close to your services while management stays centralized.

The **Classic Gateway (Universal)** is the established API Manager gateway runtime. It is suitable when you need the traditional gateway behavior and Synapse-based mediation capabilities documented under Classic Gateway.

This model is ideal for organizations that require:

- Full control over runtime environments
- Data residency and compliance alignment
- Isolation across network boundaries
- Flexible deployment topologies (VM, Docker, Kubernetes)

With Choreo Gateways, you get the best of both worlds: **centralized API management** and **localized runtime execution**.

For more information, see:

- [Getting Started with Platform Gateway]({{base_path}}/api-gateway/platform-gateway/getting-started/)
- [Getting Started with Classic Gateway]({{base_path}}/api-gateway/overview-of-the-api-gateway/)

---

## Third-Party Gateways

Choreo API Manager also supports a federated gateway model, allowing you to manage APIs deployed on supported external gateway platforms.

This approach enables organizations to:

- Govern APIs across multiple gateway vendors
- Maintain a single source of truth for API definitions and policies
- Achieve consistency in security, lifecycle, and governance across distributed environments

For more information, see:

- [Federated Gateways Overview]({{base_path}}/api-gateway/federated-gateways/overview/)

---

## Related tutorials

- [Choreo's Centralized API Management: The Single Control Plane for Multiple Gateways]({{base_path}}/tutorials/single-control-plane-for-multiple-gateways/)
