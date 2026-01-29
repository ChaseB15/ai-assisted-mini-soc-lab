Ubuntu Version:
  <img width="252" height="94" alt="image" src="https://github.com/user-attachments/assets/7d3f57dc-ce93-4a9c-8f57-31e63ab2b384" />
Successful installation of Docker:
  <img width="892" height="165" alt="image" src="https://github.com/user-attachments/assets/e1ac186a-99a5-4d30-9968-1fd39d3b8984" />
Verified Docker runtime with docker ps
  <img width="968" height="345" alt="image" src="https://github.com/user-attachments/assets/aedef59a-e4de-45ac-9d55-c358881f6ac7" />
  Safeline containers already running healthy from a previous firewall project
  Confirmed no port conflicts between safeline and Wazuh before Wazuh installation
Initial compose referenced Wazuh 5.0.0 images which are not available on Docker Hub
  Fixed by deploying Wazuh 4.7.5 with git
