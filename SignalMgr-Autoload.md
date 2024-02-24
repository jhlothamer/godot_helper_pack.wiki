## Overview
This autoload allows for the registration of publishers and subscribers of signals.  This alleviates the issue of getting a reference to a node or object in your game in order to connect a function to one of its signals.  This is particularly handy for dynamically created game objects.

## Sample Usage
In this sample usage we have an enemy scene that needs to let the score counter know that it has died.  The score counter will then add points to the player's score.  The enemies are dynamically spawned during the game, while the score counter is a UI element inside the game's HUD.

### Enemy Scene
In the enemy scene's script it needs to register itself as a publisher of a signal as follows.

    func _ready():
        SignalMgr.register_publisher(self, "enemy_died")

Then the enemy emits its signal as usual.

### Score Counter Scene
In the score counter scene's script it needs to register itself as a subscriber of the enemy_died signal.

    func _ready():
        SignalMgr.register_subscriber(self, "enemy_died")

The register_subscriber assumes that the subscriber has a "_on_enemy_died" function.  However, the function accepts a third parameter for a different function name.

So, in the score counter script we'll have the handler function

    func _on_enemy_died():
        _score += 10
        # update score label or other visuals


## Functions

### register_publisher(publisher, signal_name)
Adds publisher to list of publishers and their signals.  Any subscriber already registered for the signal when the publisher/signal is registered has their handler function connected to the publisher's signal.

### register_subscriber(subscriber, signal_name, optional_handler_function_name="")
Adds a subscriber to the list of subscribers and their signals.  Any publisher already registers for the signal when the subscriber is registered gets connected (signal-wise) to the subscriber's handler function.

### unregister(publisher_or_subscriber)
Remove given object from the list of publishers or subscribers.  If the object is enlisted as both publisher and subscriber, then will be removed from both lists.

If the publisher/subscriber is a Node, then calling unregister is not necessary.  Once the node has left the scene tree, it will be automatically unregistered.

### unregister_publisher(publisher)
Remove given object from the list of publishers.

If the publisher is a Node, then calling unregister is not necessary.  Once the node has left the scene tree, it will be automatically unregistered.

### unregister_subscriber(subscriber)
Remove given object from the list of subscribers.

If the publisher/subscriber is a Node, then calling unregister is not necessary.  Once the node has left the scene tree, it will be automatically unregistered.


### clear()
Clears all publisher and subscriber lists.


