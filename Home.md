
``` mermaid
classDiagram
    note "'!' means exposed to editor"
    note "base class function ommitted unless overridden"
    note "_tick() is triggered by a timer ending"
    class Game{
        Player player
        Array pawns
        Plot plots 
        _tick()
    }

    class Player{
        ! int money
        Array upgrades
        _tick()
    }

    class Plot{
        Attraction attraction 
        ! int unlock_cost
        ! bool unlocked
        ! bool built
    }

    class Attraction{
        int cost 
        int wow
        _tick()
    }
    
    class Pawn{
        float movement_speed
        Vector2 movement_target_position
        bool idle
        NavigationAgent2D navigation_agent
        array[Plot] attractions 
        enum Mood
        _ready()
        actor_setup()
        set_movement_target(Vector2)
        _physics_process(delta)
        _tick()
        _think()
        _spend()
    }

    class Tree {
        int apple_count
        int apple_regrow_time
        int grow_time
        enum Growth
        _tick()
    }
    Game --> Player: Has
    Game --> Plot: Has
    Plot --> Attraction: Have
    Game --> Pawn: Creates
    Attraction -- Tree
    
    
  
  
```