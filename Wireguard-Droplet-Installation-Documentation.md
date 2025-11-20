#Docker DigitalOcean Lab03 System Administration  

Start with creating an account with DigitalOcean using the link for 200 free credits. Though it asks for payment information, your card should not be charged. Once within your DigitalOcean account, create a new Droplet with the following specifications: 

- Ubuntu 24.04 

- Basic 

- Regular Intel CPU 

- Normal SSD 

Use the DigitalOcean website or your terminal to open the Droplet’s command line. Install Docker onto the Droplet. As stated in the previous installation document, here are the steps to install Docker: 

I set up the apt repository using the following commands: 

- sudo install -m 0755 -d /etc/apt/keyrings 

-- installs the keyrings for the repository 

- sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc 

-- visits the https website for downloading docker 

- sudo chmod a+r /etc/apt/keyrings/docker.asc 

-- chmod changes file or directory permissions 

- sudo tee /etc/apt/sources.list.d/docker.sources <<EOF 
Types: deb 
URIs: https://download.docker.com/linux/ubuntu 
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") 
Components: stable 
Signed-By: /etc/apt/keyrings/docker.asc 
EOF 

-- writes a file by reading the input and sending it to the file. <<EOF  indicates that the string “EOF” input will end the input reading and save the file 

- sudo apt update 

-- updates the system to refresh the repositories for the later steps 

*Using sudo on all of these commands allows root permissions 

Since the VM did not have an installer app to use, I used the terminal to install Docker. I used the command “sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin" to download the docker compose files. It is the regular sudo apt install (package) format, but lists many packages consecutively to download multiple. 

Then, I checked if it was working with “sudo systemctl status docker” and received this output. As you can see, the docker is enabled and active. The systemctl command is often used for enabling programs or checking their status. 

Looking back, I should have taken a screenshot of the docker-compose.yml file before deleting the droplet, but it slipped my mind. This is the general yml file configuration for wireguard: 

Grouped object 

I changed the timezone (TZ) to America/Chicago and replaced the value of SERVERURL with the ip address of my droplet, which was 159.89.147.8. 

Then, once wireguard is set up, change into the /wireguard directory with “cd /wireguard” and run “docker-compose up –d" to create Wireguard 

Once the creation message pops up, run “docker-compose logs -f wireguard” to get the QR codes for each of the peers from the environment portion of the yml  file. 

Visit ipleak.net to display your own ip address, then download Wireguard on your devices and scan the QR codes to create a tunnel. Revisit ipleak.net to verify that the ip address displayed is that of the Droplet. 

 

 