# serverless_aws_ec2

step 1
create EC2 instance in AWS
connect ssh
sudo apt-get update

step 2
install Serverless Framewok

sudo apt install npm
npm i serverless -g
serverless --version
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

step 3
Install AWS 
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
Create IAM user and Give the all permission
aws configure
