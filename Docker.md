- bridge network is a virtual private network that Docker creates inside your computer so your containers can talk to each other.
containers on the same bridge network can find each other instantly using their service names. 
Containers outside this network cannot talk to containers inside it unless you explicitly give them permission or expose ports. It keeps your database and cache safely hidden from unrelated apps running on your computer

# terms

- Image: packaged template containing application code and dependencies
- Container: A running instance of an image.
- Dockerfile: Instructions for building an image.
- Docker Compose: A tool to run multiple related containers together