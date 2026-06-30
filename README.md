*This project has been created as part of the 42 curriculum by achowdhu.*

# NetPractice

## Description
NetPractice is a system administration and networking exercise from the 42 curriculum. The objective is to build a practical understanding of TCP/IP addressing by solving 10 progressively challenging network configuration puzzles.

Each level presents an incomplete or broken network diagram. The task involves calculating and configuring IP addresses, subnet masks, and routing tables to establish successful communication between all hosts and routers. The project focuses entirely on networking logic and subnetting math rather than coding.

## Instructions

### Running the Training Interface
1. Extract the training interface from the archive:
   ```bash
   tar -xf resources.tgz
   ```
2. Open `index.html` in any web browser to launch the interface natively, without needing a server or installation.
3. Fill in the empty fields (IP addresses, subnet masks, routes) and click **Check** to validate the network paths.
4. Once a level is solved, click **Get my config** to export the configuration as a file.

### Submission
Completing the project involves solving and exporting all 10 levels. To submit the project, place all 10 exported configuration files directly at the root of the repository.

## Resources

### Networking Concepts Studied
This project covers the practical application of the following networking fundamentals:
* **TCP/IP addressing:** IPv4 address structure, classes, and CIDR notation.
* **Subnet masks:** Calculating network addresses, host ranges, and block sizes.
* **Default gateways:** Routing outbound traffic outside of a local subnet.
* **Routing tables:** Configuring next-hop routes and default routes across routers.
* **Routers and switches:** Differentiating hardware roles at Layer 2 versus Layer 3.
* **OSI model:** Focusing heavily on the Network layer (Layer 3) and packet delivery.

### References
| Resource | Description |
| :--- | :--- |
| [You suck at subnetting](https://www.youtube.com/watch?v=5WfiTHiU4x8&list=PLIhvC56v63IKrRHh3gvZZBAGvsvOhwrRF) | Video series covering TCP/IP addressing, subnet masks, and CIDR notation from the ground up. |
| [What is the OSI Model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/) | Overview of the 7 OSI layers. |
| [What is the Internet Protocol?](https://www.cloudflare.com/learning/network-layer/internet-protocol/) | Detailed explanation of how IP addresses function. |

### AI Usage
AI was utilized as a Socratic study partner during this project. It helped guide the understanding of subnetting logic, verify routing table configurations, and diagnose network topology errors. No solutions or configuration files were generated directly; the tool simply deepened conceptual understanding and assisted with the formatting of this documentation.