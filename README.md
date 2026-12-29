# Docker practice repo - multistage build

1. Multistage builds ensure that the production build is lightweight.
2. From a security standpoint, it ensures that only the necessary files are coming up in the build
3. The process is ran using a non root user for security purpose (eventhough containers are independent)
4. Dev dependencies are omitted 