Welcome to the Learning Jenkins wiki!

# ### # LearningJenkins:

In this Blog, you will learn how to install Jenkins on Linux. On RPM-based distributions, such as Red Hat Enterprise Linux (RHEL), CentOS, Fedora or Scientific Linux, you can install Jenkins through yum.

## ### # Installation of a stable Jenkins version

sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat-stable/jenkins.repo

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/JenkinsRepo.PNG)
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key

sudo yum install jenkins

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/jenkins2.PNG)



### #Installation of Java on Linux
Jenkins requires Java in order to run, yet certain distros don’t include this by default. To install the Open Java Development Kit (OpenJDK) run the following:
sudo yum install java

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/InstallJava.PNG)


### #How to configure jenkins user with sudo access

vi /etc/sudoers
add following entries in sudoers file
jenkins ALL=(ALL)  NOPASSWD: ALL

Defaults    !requiretty

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/jenkins3.PNG)


### #How to change jenkins user shell for interactive session

change the user jenkins shell in /etc/passwd file to /bin/bash from sbin/nologin for interctive session .Also you can use this user to login all build and slave machines for advances build tasks.By the way this user jenkins will create during jenkins instalation by default.No additional configuration is required to create the user

vi /etc/passwd

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/jenkins4.PNG)

### #How to enable and start Jenkins service

Execute below commands

systemctl enable jenkins

systemctl start jenkins

systemctl status jenkins

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/jenkins5.PNG)

### #How to allow jenkins port in Firewall
Note this is optional step.All distrunition we may not need below steps.If Jenkins is not accessble even if service up and running we have to execute below steps
By default some of the distributions will block default 8080 port of jenkins.In thatuse we have to do allow 8080 port explisitly from server firewall config.

firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload

### #Configure jenkins
Login Jenkins with http://{{Hostname}}:8080/

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/Jenkins6.PNG)

to Unlock we have enter value from master server /var/lib/jenkins/secrets/initialAdminPassword

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/Jenkins7.PNG)

Enter the intital password and click Continue you wil lsee below screen.

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/Jenkins8.PNG)

Select Suggested Plugin to Proceed. then as a next step it will show below screen
![](https://github.com/vpepalla/LearningJenkins/blob/master/images/Jenkins9.PNG)
Fill the form to Create First Admin User.Else you wish want to continue as Admin you can up to the choice of user.

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/Jenkins10.PNG) 

After enter the form it will display below screen.

![](https://github.com/vpepalla/LearningJenkins/blob/master/images/Jenkins11.PNG) 





