# OSI Model

- conceptual framework to describe how data is transmitted across a network using a structured seven-layer architecture; each layer refer to a set of responsibilities and protocols that solve one part of the communication problem

- What layers achieve? separation of concerns(dev writing app doesnt care about radio freq or copper wires, just hands data to next layer), modular idpdce(can change one layer without breaking other. eg. with evoln to 5g only physical and dll changed, rest remained identical), universal sdzn & interopblt; isolated troubleshooting(can test layer by layer)

- why layers? If you had to write a single piece of software that simultaneously designed a physical fiber-optic cable, routed a packet across the globe, ensured no data was lost, and rendered a webpage in a browser, it would be impossible to build, fix, or update

