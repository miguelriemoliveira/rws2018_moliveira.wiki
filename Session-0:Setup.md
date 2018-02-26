# Create a folder for the workshop

In you catkin workspace, create a folder which will contain all the code for the workshop

    mkdir ~/catkin_ws/src/rws2018

# Create a git hub repository and clone
Go to

    https://github.com/

and sign in (register if you have not before). Create your first repository, naming of the repository should be: 

    rws2018_<f><lastname>

if you are called **f**irstname **lastname**. 
In my case, Miguel Oliveira, I created the repository rws2018_moliveira.

Now you can clone the repo (check in your github page the url of your repo)
   
    cd ~/catkin_ws/src/rws2018
    git clone https://github.com/miguelriemoliveira/rws2018_moliveira.git

# Create a ROS package inside the repo

    cd ~/catkin_ws/src/rws2018/rws2018_moliveira
    catkin_create_pkg player_moliveira std_msgs rospy roscpp

package name should be player_flastname, if you are called **f**irstname **lastname**. _std_msgs rospy roscpp_ are other ros packages from which our package depends. Other may be added later, but its better to always put these from the start.

# Sync your git repo

Now that we have created a new ros package inside the repo, we should synchronize our local copy of the repo with the master version.

    cd ~/catkin_ws/src/rws2018/rws2018_moliveira
    git status
    git add player_moliveira
    git status
    git commit -m "Added a ros package"
    git push


