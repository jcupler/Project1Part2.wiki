Setup steps:
EC2 -> Instances -> Launch an Instance

Choose Ubuntu on the Application & OS Image
<img width="1069" height="757" alt="image" src="https://github.com/user-attachments/assets/2624159d-94e3-4752-95f5-e5bd378cad38" />

In Network settings, check the box to allow HTTP traffic from internet. Use the existing vockey keypair name.

<img width="1089" height="808" alt="image" src="https://github.com/user-attachments/assets/dd68b895-1d1f-404c-8c40-fc7fe5419874" />

Launch instance.

SSH into the EC2 instance via OpenSSH, PuTTy, or some other mechanism.

Then run the following command to install docker:
`sudo apt update -y && sudo apt install docker.io`

<img width="490" height="161" alt="image" src="https://github.com/user-attachments/assets/c62eaec8-805c-4d2c-b4ce-9b8a154535c4" />

Run the following to clone the repo.
`git clone https://github.com/jcupler/Project1Part2.git`

<img width="490" height="95" alt="image" src="https://github.com/user-attachments/assets/c571df7b-eeea-4819-a4d0-5c4fcc0161b6" />

`cd Project1Part2` (basically just navigate where the Dockerfile is)

<img width="247" height="16" alt="image" src="https://github.com/user-attachments/assets/b4c0ebef-2e43-4110-8df7-249197813557" />

If using already built image (what the video assumes):
`sudo docker load -i src/DockerContainer/app.tar.gz`
`sudo docker run -p 80:80 -d app:latest`

<img width="513" height="46" alt="image" src="https://github.com/user-attachments/assets/49a2026a-5df7-4ebe-b4f3-0be9728c725d" />

To build from scratch: 
`docker build --no-cache=true -t app:latest .`

<img width="617" height="308" alt="image" src="https://github.com/user-attachments/assets/a91233ca-0507-4fd6-85de-7c35b2594f8c" />

From there, either run directly as show above, or save the image to /src/DockerContainer:
`docker save app:latest | gzip > src/DockerContainer/app.tar.gz`

Either way, you should be able to connect using the public IPv4 on port 80

<img width="1917" height="1033" alt="image" src="https://github.com/user-attachments/assets/a6c25f80-e4e4-495d-bd8e-deabbac8b550" />




