## Overview

This autoload allows for references of services to be registered and obtained using a GDScript class as a registration/lookup key.

A service is any object that has already been created and stands ready for use. The autoloads that you can add to your Godot Engine project are services. The GDScript language facility allows you to get a reference to one of these autoloads simply by using it's name in your GDScript code.

There are other components in games that can be treated as a service as well, but do not need to be ever-available like the autoload singletons are. For example, a HUD (Heads Up Display) is typically used in a game to house UI elements and communicate to the player. The HUD could be registered as a service so that any game component can get a reference to it and command it to do something or get information from it. The player component itself could be a service if for no other reason than to allow AI code to ascertain the player's location and/or state.

## Sample Usage
In this sample usage the HUD has a function "show_message" that shows a message in the middle of the screen. While this sample wont go into detail about this, such a "show_message" facility could accommodate multiple messages and even message types (normal, warning, critical, etc.).

## HUD Scene

The HUD will need to register itself as a service, using it's class as a registration key.

    class_name HUD
    extends CanvasLayer
    
    func _enter_tree():
        ServiceMgr.register_service(HUD, self)
    
    func show_message(msg):
        # show message in UI

Note that in Godot 3.x, we could not use the class name of a script in that same script.  So, for code that was originally written in Godot 3.x, you will see the get_script() function call instead.  This is equivalent to the better looking Godot 4.x syntax.  This is mentioned in case you see this in existing documentation/code examples/unit tests using get_script() instead.

    #how register_service() had to be done in Godot 3.x
    class_name HUD
    extends CanvasLayer
    
    func _enter_tree():
        #use get_script() instead of HUD class name
        ServiceMgr.register_service(get_script(), self)


### Door Scene
Now any other scene that makes up the game level can get a reference to the HUD with the ServiceMgr and show a message. In this sample the door scene will let the player know it's locked when they try to open it.

    func open() -> bool:
        if locked:
            var hud: HUD = ServiceMgr.get_service(HUD)
            if hud:
                hud.show_message("Door is locked")
            else:
                print("Door is locked")
            return false
        # open door
        return true
        
Here we see something nice about using services: the option to gracefully degrade functionality. Rather than throw an error trying to call a function on a bad reference, we just check if we got the HUD service and do something else if we didn't.

## Functions

### register_service(class, implementation, optional_name="")
Registers a service implementation. The implementation can be "named", meaning that you can provide different flavors or strategies of a service.


### get_service(class, optional_name="")
Gets a reference to the service or null if one is not registered.


### unregister_service(class, optional_name="")
Remove a service from registration.

If the publisher/subscriber is a Node, then calling unregister_service is not necessary. Once the node has left the scene tree, it will be automatically unregistered.
