# Introduction to cpp

We will do a very brief introduction to cpp, with the goal of allowing you to understand the ROS code we will supply.

However, a deep study of cpp is out of the scope of this workshop. You can check several cpp courses online, e.g.:

[http://www.cplusplus.com/doc/tutorial/](http://www.cplusplus.com/doc/tutorial/)

[https://class.coursera.org/cplusplus4c-002/lecture](https://class.coursera.org/cplusplus4c-002/lecture)

We will use c++ functionalities to create code for our game. Later on we will plug in the ROS stuff to this code skeleton.

# Setup

First lets create a file:

    cd ~/catkin_ws/src/rws2018/rws2018_moliveira/player_moliveira/src
    touch player_moliveira_node.cpp

and paste the following inside the file:

```cpp
#include <iostream>
    
int main()
{
    std::cout << "Hello world" << std::endl;           
    return 1;                                                      
}
```

Editing _CMakeLists.txt_, compiling with _catkin_make_ and executing with _rosrun_

# Classes, constructor and public atributes

Create a class _Player_, with a constructor which receives as argument an _std::string_.

```cpp
#include <iostream>                                                                                     

class Player
{
    public:

    Player(std::string name)
    {
        this->name = name;
    }


    std::string name;

    private:

};

int main()
{

    std::string player_name = "moliveira";
    //Creating an instance of class Player
    Player player(player_name);

    std::cout << "Created an instance of class player with public name " << player.name << std::endl;
}
                                                                                   
```

# Private attributes and accessors

```cpp
#include <iostream>

class Player
{
    public:

    //Constructor with the same name as the class
    Player(std::string name) { this->name = name;}

    //Set team name, if given a correct team name (accessor)
    int setTeamName(std::string team)
    {
        if (team=="red" || team=="green" || team=="blue")
        {
            this->team = team;
            return 1;
        }
        else
        {
            std::cout << "cannot set team name to " << team << std::endl;
            return 0;
        }
    }

    //Gets team name (accessor)
    std::string getTeam(void) {return team;}
    
    std::string name; //A public atribute

    private:
    std::string team;
};

int main()
{
    //Creating an instance of class Player
    Player player("moliveira");
    player.setTeamName("red");
                                                                                                        
    std::cout << "player.name is " << player.name << std::endl;
    std::cout << "team is " << player.getTeam() << std::endl;
}

```

## Function overload and function argument default values

```cpp
#include <iostream>

class Player
{
    public:

    //Constructor with the same name as the class
    Player(std::string name) { this->name = name;}

    int setTeamName(int team_index = 0 /*default value*/)
    {
        switch (team_index)
        {
            case 0: 
                return setTeamName("red"); break;
            case 1: 
                return setTeamName("green"); break;
            case 2: 
                return setTeamName("blue");  break;
            default: 
                std::cout << "wrong team index given. Cannot set team" << std::endl; break;
        }
    }

    //Set team name, if given a correct team name (accessor)
    int setTeamName(std::string team)
    {
        if (team=="red" || team=="green" || team=="blue")
        {
            this->team = team;
            return 1;                                                                                   
        }
        else
        {
            std::cout << "cannot set team name to " << team << std::endl;
            return 0;
        }
    }

    //Gets team name (accessor)
    std::string getTeamName(void) {return team;}
    
    std::string name; //A public atribute

    private:
    std::string team;
};

int main()
{
    //Creating an instance of class Player
    Player player("moliveira");
    player.setTeamName("red");
    player.setTeamName(2);
    std::cout << "player.name is " << player.name << std::endl;
    std::cout << "team is " << player.getTeamName() << std::endl;

}
```

# Class inheritance, passing arguments to superclass constructor

```cpp

class Player 
// ... (hidden for better visualization)

//Class myPlayer extends class Player
class myPlayer: public Player
{
    public: 
                                                                                                        
    myPlayer(std::string name, std::string team): Player(name)
    {
        setTeamName(team);
    }
};

int main()
{
    //Creating an instance of class Player
    myPlayer my_player("moliveira","green");
    std::cout << "my_player.name is " << my_player.name << std::endl;
    std::cout << "team is " << my_player.getTeamName() << std::endl;
}


```

# Namespaces

We can use namespaces to group functions, classes, variables, etc under a common name.

For example, all opencv stuff is under the namespace _cv::_

In the following code, we created our own namespace. In addition, we are using a _shortcut_ to the namespace _std_

```cpp

#include <iostream>

using namespace std;                                                                                    

namespace rws_moliveira
{

class Player **//hidden for better visualization**

//Class myPlayer extends class Player
class myPlayer: public Player **//hidden for better visualization**

} //end of namespace rws_moliveira
                                                                                                        
int main()
{
    //Creating an instance of class Player
    rws_moliveira::myPlayer my_player("moliveira","green");
    cout << "my_player.name is " << my_player.name << endl;
    cout << "team is " << my_player.getTeamName() << endl;                                              
}
```

# _std::vector_, _boost::shared_ptr_, templates and references

A class team should contain a list of players.

```cpp
#ifndef _TEAM_H_
#define _TEAM_H_

/* _________________________________
   |                                 |
   |           INCLUDES              |
   |_________________________________| */

//System includes
#include <iostream>
#include <vector>

//Boost includes
#include <boost/shared_ptr.hpp>

//ROS includes
#include <ros/ros.h>
#include <tf/transform_listener.h>
#include <tf/transform_broadcaster.h>


/* _________________________________
   |                                 |
   |              CODE               |
   |_________________________________| */

using namespace std;
using namespace boost;
using namespace ros;

/**
 * @brief The namespace of this lib
 */
namespace rwsfi2016_libs
{

  /**
   * @brief Contains a list of all the players on a team
   */
  class Team
  {
    public: 
      /**
       * @brief Constructor
       * @param team_name the team name
       */
      Team(string team_name)
      {
        name = team_name; 

        vector<string> list_of_players;
        NodeHandle node;
        node.getParam(name, list_of_players);

        if (!list_of_players.size())
        {
          ROS_ERROR("Could not get %s team parameters. Make sure rosparams red, green and blue are set. For example:\nrosparam set red [\"red_player1\",\"red_player2\"]", name.c_str());
          shutdown();
        }

        for (size_t i=0; i < list_of_players.size(); ++i)
        {
          players.push_back(list_of_players[i]);
        }
      }

      /**
       * @brief Prints the name of the team and the names of all its players
       */
      void printTeamInfo(void)
      {
        cout << "Team " << name << " has the following players:" << endl;

        for (size_t i=0; i < players.size(); ++i)
          cout << players[i] << endl;
      }

      /**
       * @brief Checks if a player belongs to the team
       * @param player_name the name of the player to check
       * @return true or false, yes or no
       */
      bool playerBelongsToTeam(string player_name)
      {
        if(find(players.begin(), players.end(), player_name) != players.end())
          return true;
        else
          return false;
      }

      /**
       * @brief The team name
       */
      string name;

      /**
       * @brief A list of the team's players
       */
      vector<string> players;


  };//end of class Team
};//end of namespace rwsfi_libs

#endif

```


```cpp

#include <iostream>
#include <vector>
#include <boost/shared_ptr.hpp>

using namespace std;                                                                                    

namespace rws_moliveira
{

class Player **//hidden for better visualization**

//Class myPlayer extends class Player
class myPlayer: public Player **//hidden for better visualization**

class Team
{
    public: 

    //Team constructor
    Team(string team, vector<string>& player_names)
    {
       name = team; 

       //Cycle all player names, and create a class player for each
       for (size_t i=0; i < player_names.size(); ++i)
       {
           //Why? Copy constructable ...
           boost::shared_ptr<Player> p(new Player(player_names[i]));
           p->setTeamName(name);
           players.push_back(p);
       }
    
    }

    void printTeamInfo(void)
    {
        cout << "Team " << name << " has the following players:" << endl;

        for (size_t i=0; i < players.size(); ++i)
            cout << players[i]->name << endl;
    }
    
    string name;
    vector<boost::shared_ptr<Player> > players;
};  

} //end of namespace rws_moliveira

int main()
{
    //Creating an list of names
    vector<string> player_names;
    player_names.push_back("moliveira");
    player_names.push_back("vsantos");
    player_names.push_back("pdias");

    //Creating an instance of class Team
    rws_moliveira::Team team("green", player_names);
    team.printTeamInfo();
} 
    
```
