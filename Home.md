CS 651 Project1 Part 2 Documentation:
Joshua Cupler - vu8062
Eric Chhun - 
Joseph Dominguez - dg6578

Website: 
Youtube:

Setup steps:
EC2 -> Instances -> Launch an Instance
Choose Ubuntu on the Application & OS Image
In Network settings, check the box to allow HTTP traffic from internet, and HTTPs 
Use the existing vockey keypair name, then launch

Then you are going to want to ssh into the instance, using the public IPv4 address
I use windows so my process is as follows:
In the canvas learner lab, I first download the .ppk file under "aws details"
Then using putty, I copy & paste the public IPv4 into the Hostname
Then click "connection", I change seconds btwn keepalives to 30
Then under "ssh", expand "auth", the click "credentials. Browse & Select Private Key file for auth (.ppk)
Then click open, then click accept on the window that pops up.

Then in the console window, enter ubuntu
Note: For the SSH instruction in the Lab's readme, it says ec2-user, but since we are using an Ubuntu image, ubuntu is the default username

Then run the following commands:
sudo apt update -y
sudo apt install docker.io
sudo apt install git
git clone https://github.com/jcupler/Project1Part2.git
cd Project1Part2 (basically just navigate where the Dockerfile is)
sudo docker build -t part2 .
sudo docker run -p 80:80 -d part2

then you should be able to connect using the public IPv4 on port 80




