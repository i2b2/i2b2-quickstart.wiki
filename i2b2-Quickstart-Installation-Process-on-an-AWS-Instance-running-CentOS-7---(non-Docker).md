### # i2b2 Quickstart Installation Process on an AWS Instance running CentOS 7

**Installation Process:**

1. ssh into your aws instance using your key and connection info identified in the AWS console
      *  ssh -i "zredssmm.pem" centos@ec2-192-54-18-255.compute-1.amazonaws.com

2. Install the initial packages needed to install i2b2-quickstart
      *  sudo yum -y install git wget unzip patch bzip2 screen

3. Start the screen utility which helps with errors
      *  screen

4. export IP_ADDRESS=[external IP ADDRESS or hostname]
      *  On AWS you must use the external IP address identified in the AWS console for your instance

5. Make a directory called git and cd into it
      *  mkdir git && cd git

6. Clone the i2b2-quickstart git repository
      *  git clone --depth=1 https://github.com/kmullins/i2b2-quickstart.git

7. Move into the i2b2-quickstart repository to prepare for the installation
      * cd i2b2-quickstart

8. This is the command that will install i2b2
      * sudo sh scripts/install/centos_first_install.sh $IP_ADDRESS 2>&1|tee first.log

9. To verify installation via the i2b2 webclient
      *  http://[ipaddress]/webclient/
         *  Remember to use the public/external IP_ADDRESS of the instance in the cmd above.
