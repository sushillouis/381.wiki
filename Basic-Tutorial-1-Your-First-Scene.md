TUTORIAL INTRODUCTION:

This first tutorial will cover the basic elements of building a scene in Ogre. The primary focus will be the [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html), [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html), and [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html). An [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) is anything represented by a mesh. A [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) is what attaches an object to your scene. Finally, the [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) is the object that organizes everything. It keeps track of the entities and nodes in your scene and determines how to display them.

We'll start with an explanation of some of the basic concepts in Ogre. Don't worry, this first tutorial has a little more explanation than the rest, but that changes very quickly once you get to the later tutorials. We will be building plenty of things. We just have to lay a little groundwork first, so you have somewhere to stand.

The full source for this tutorial is [here](https://github.com/sushillouis/381/tree/main/tutorials/tutorial1).

Prerequisites
This tutorial assumes that you already know how to set up an Ogre project and compile it successfully. If you need help with this, then read [Setting Up An Application](https://github.com/sushillouis/381/wiki/Setting-Up-An-Application).

![final-render-window](https://github.com/sushillouis/381/blob/main/tutorials/tutorial1/img/ogre-heads.png)

## How Ogre Works
We are going to provide a quick introduction to the basic elements of an Ogre scene.

### SceneManager
Everything that appears on the screen is managed by the [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html). The [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) keeps track of the locations and other attributes of the objects in your scene. The [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) also manages any cameras that you add to your scene. There are multiples types of [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html)s. There are managers focused on rendering terrain and other managers focused on rendering BSP maps. The different types of [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) are listed here.

### [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)
[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s carry information that is used for all of the objects that are attached to it. An [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) is not rendered in your scene until it is attached to a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html). In addition, a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) is not a visible object in your scene. It only holds abstract information like location and orientation. Only when it is connected to something like an [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) is that information used to actually render something in the scene.

[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s can have more than one object attached to them. We may want to have a light that will follow a character around in a scene. To do this, we could attach both the character [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) and the light to the same [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html). This will cause them both to share the same location information. We can even attach [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s to other [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s. This is useful in many circumstances. Imagine you have a character and you want to attach a tool to their hand. You wouldn't want to attach the tool to [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) for the entire character. Instead, you could attach a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) representing their hand to the character's main [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html), and then attach the tool [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) to that "child" [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html). more complicated uses of [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s will be covered in later tutorials.

One final thing to keep in mind about [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s is that their position is always relative to their parent [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) and each [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) creates a root Node to which all other [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s are attached.

### [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html)
An [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) is one type of object that you can render in your scene. It is anything that is represented by a 3D mesh. Even terrain objects are very large entities. Lights, Billboards, Particles, and Cameras are examples of scene elements that are not entities. Ogre uses a well-known design pattern that separates renderable objects from information like their location. This means that you don't directly place an [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) into your scene. Instead, you place a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) into your scene, then attach your [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) to that [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html). The [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) is then rendered using information taken from the [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html).

## Setting Up the Scene
It's finally time to start building something in our scene. The first thing we want to do is turn on the lights. Add the following to `TutorialApplication::createScene`:
```cpp
mSceneMgr->setAmbientLight(Ogre::ColourValue(0.5, 0.5, 0.5));
```
The `setAmbientLight` method takes an `Ogre::ColourValue`. The three values represent the red, green, and blue values of the colour, and they range between 0 and 1.

`mSceneMgr` is a variable that is defined in BaseApplication. There are a number of variables, like mCamera, that we inherit from BaseApplication. They will be introduced as we need them.

The next thing we do is ask the [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) to create an [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html).
```cpp
Ogre::Entity* ogreEntity = mSceneMgr->createEntity("ogrehead.mesh");
```
The parameter given to this function must be a mesh that was loaded by Ogre's resource manager. For now, resource loading is one of the many things that BaseApplication is taking care of for us. It will be explained further in later tutorials.

Now that we have an [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html), we need to create a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) so the [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) can be displayed in our scene. Every [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) has a root node. That node has a method called createChild[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) that will return a new [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) attached to the root. In older versions of Ogre, you were required to provide a unique name for your Entities and [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s. This is now optional. Ogre will generate names for them if you do not provide one.
```cpp
Ogre::SceneNode* ogreNode = mSceneMgr->getRootSceneNode()->createChildSceneNode();
```
We save the [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) pointer that is returned by the method so that we can attach our [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) to it.
```cpp
ogreNode->attachObject(ogreEntity);
```
Lights will be covered in detail in the next tutorial, but we will still add a simple one to this scene as a teaser. New Light objects can also be requested from the [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html). We give the Light a unique name when it is created.
```cpp
Ogre::Light* light = mSceneMgr->createLight("MainLight");
```
Once the Light is created, we set its position. The three parameters are the x, y, and z coordinates of the location we want to place the Light.
```cpp
light->setPosition(20, 80, 50);
```
We now have a basic scene set up. Compile and run your application. You should see an Ogre's head on your screen. This is only the beginning...

![single-ogre-head](https://github.com/sushillouis/381/blob/main/tutorials/tutorial1/img/ogre-head.png)

Coordinates Systems
Before we go on, let's cover some basics of Ogre's coordinate system. Ogre, like many other graphics engines, uses the x-z plane as the "floor" in a scene. This means that the y-axis is the vertical axis to ensure Ogre is using a right-handed coordinate system.

![Cartesian coordinate system](https://github.com/sushillouis/381/blob/main/tutorials/tutorial1/img/coordinate-system.png)

The x-axis starts with negative values to the left and increases to the right (passing through zero at the origin). The z-axis runs forwards and backwards. The positive direction of the z-axis points "out of the screen". So if a character walks towards the screen, then its z value will be increasing. Finally, the y-axis runs from the bottom to the top. Values that are "below ground" are negative. Don't take these terms in parenthesis literally. You can put the ground wherever you want. It is just to help you orient yourself in the scene.

When you run your application, notice how your Ogre head is facing towards the camera down the positive z-axis. This is a property of the mesh itself and the orientation of the camera. Cameras are covered in a later tutorial. The Ogre head is sitting at the origin of our world, (0, 0, 0). The direction the head is facing by default is a result of which way it was facing when it was originally modeled. You can effectively change this from within Ogre as well, but it will require some knowledge of quaternions, which aren't really covered until the Intermediate Tutorials.

Ogre uses a vector class to represent positions and directions. There are vectors defined for 2-4 dimensions. They are called Vector2, Vector3, and Vector4 - Vector3 being the most commonly used by far. If you are not familiar with the concept of vectors it is highly recommended to learn a little before attempting these tutorials. Even though Ogre is an abstraction over many of the complications involved with OpenGL and DirectX, there is still no escaping some mathematical concepts. Vectors and basic linear algebra will be some of the most useful things you can learn if you intend to proceed with 3D rendering. This site has produced a nice primer on vectors focused on game programmers.

Adding Another [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html)
It's time to get back to the coding. With our first [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html), we did not specify the location we wanted anywhere. Many of the functions in Ogre have default parameters. The [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)::createChild[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) method can take three parameters, but we called it with none. The parameters are the name, position, and rotation of the [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) being created. We've already mentioned that Ogre generates a unique name for us. It also uses (0, 0, 0) as a default position.

First, let's move the camera so we can fit more Entities on screen. Place this call right after you set the ambient light in createScene:
```cpp
mCamera->setPosition(0, 47, 222);
```
Now, let's create another [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) and [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html), but this time we'll give it a new position.
```cpp
Ogre::Entity* ogreEntity2 = mSceneMgr->createEntity("ogrehead.mesh");
 
Ogre::SceneNode* ogreNode2 = mSceneMgr->getRootSceneNode()->createChildSceneNode(
  Ogre::Vector3(84, 48, 0));
ogreNode2->attachObject(ogreEntity2);
```
This is the same thing we did the first time, except we are now providing a Vector3 to our createChild[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) method. This will override the default position. Remember, the [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)'s position is always relative to its parent. In this case, the parent [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) is the root [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html), which is positioned at (0, 0, 0) by default.

Compile and run your application. Your Ogre head should have a buddy.

![two-ogre-heads](https://github.com/sushillouis/381/blob/main/tutorials/tutorial1/img/two-ogre-heads.png)

## More About Entities
The [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) class is very extensive. We will now introduce just a few more of its methods that will be useful. The [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) class has setVisible and isVisible methods. If you want an [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) to be hidden, but you still need it later, then you can use this function instead of destroying the [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) and rebuilding it later.

Note: Entities do not need to be pooled like they are in some graphics engines. Only one copy of each mesh and texture is ever loaded into memory, so there is not a big savings from trying to minimize the number of Entities.

The getName method returns the name of an [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html), and the getParent[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) method returns the [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) that the [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) is attached to. In our case, this would be the root [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html).

## More About [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s
The [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) class is very complex. For now, we will only cover some of the most useful methods.

You can set the position after creating the node with setPosition. This is still relative to its parent node. You can move an objective relative to its current position by using translate.

[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s are used to set a lot more than just position. They also manage the scale and rotation of objects. You can set the scale of an object with setScale. And you can use yaw, pitch, and roll to set the object's orientation. You can use resetRotation to return the object to its default orientation. Finally, you can use rotate to perform more complicated rotations. This will again involve the use of quaternions, which will not be covered until the Intermediate Tutorials.

We've already used the attachObject method of a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html). There are few more methods that are useful for dealing with the objects that are attached to a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html). You can use numAttachedObjects to return the number of children attached to your node. You can use one of the many versions of getAttachedObject to retrieve one of the [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)'s children. The method detachObject can be used to remove a specific child node, and detachAllObjects can be used to remove all.

Since the position of a child node is relative to its parent, it makes it very easy to move large groups of nodes together. For example, if we changed this line:
```cpp
Ogre::SceneNode* ogreNode2 = mSceneMgr->getRootSceneNode()->createChildSceneNode(
  Ogre::Vector3(84, 48, 0));
```
To this:
```cpp
Ogre::SceneNode* ogreNode2 = ogreNode->createChildSceneNode(
  Ogre::Vector3(84, 48, 0));
```
Then our new node would be parented directly to the [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) for our first [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html). This would mean that moving ogreNode would also move ogreNode2. It would also mean that the position of ogreNode2 would be relative to ogreNode.

If you're having trouble with the idea of a relative location, then maybe an example will help. Let's say we put our first node, ogreNode, at (10, 10, 10) and attach ogreNode2 directly to ogreNode. Then we set the position of ogreNode2 to be (-10, -10, -10). To figure out where ogreNode2 will be displayed we add its position to the position of its parent.
```
(10, 10, 10) + (-10, -10, -10) = (0, 0, 0)
  ogreNode        ogreNode2
   parent           child
```
So this means that ogreNode2 would actually be placed at (0, 0, 0) in our world, even though we set its position to (-10, -10, -10). If we detached this node and reattached it to the root [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html), then it would really be displayed at (-10, -10, -10), because:
```
(0, 0, 0) + (-10, -10, -10) = (-10, -10, -10)
   root        ogreNode2
  parent         child
```
Take a few seconds to soak this in. Relativity is hard. That's why it took an Einstein to really figure it out.

Lastly, you can get a [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) or [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) by its name (if you gave it one), by calling get[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) or getEntity, which are [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) methods. This way you don't have to keep a pointer to all of your [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s. You should generally only define pointers for nodes you will use often.

Changing An [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html)'s Scale
We can set the scale of an [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) by calling setScale. This method allows us to provide a scale factor for each dimension. Let's add another Ogre head and give it a different scale for demonstration. We will also position it so it fits well on the screen.
```cpp
Ogre::Entity* ogreEntity3 = mSceneMgr->createEntity("ogrehead.mesh");
 
Ogre::SceneNode* ogreNode3 = mSceneMgr->getRootSceneNode()->createChildSceneNode();
ogreNode3->setPosition(0, 104, 0);
ogreNode3->setScale(2, 1.2, 1); 
ogreNode3->attachObject(ogreEntity3);
```
Compile and run your application. You should see a fat Ogre head up top.

![Image](https://github.com/sushillouis/381/blob/main/tutorials/tutorial1/img/three-ogre-heads.png)

## Rotating An [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html)
An [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html)'s rotation can be changed using the yaw, pitch, and roll methods.

![rotations](https://github.com/sushillouis/381/blob/main/tutorials/tutorial1/img/rotations.png)

These methods will take either an Ogre::Degree or Ogre::Radian. As the picture demonstrates, rotation around the y-axis is called yaw, around the x-axis is called pitch, and around the z-axis is called roll. These are terms often used in describing the movements of an aircraft.

There is a well-known trick for remembering which direction is a positive rotation around an axis. It is called the right-hand rule. Point your thumb in the direction of the axis, and the direction your fingers curl towards is the positive direction. You can now see why these are often called "right-handed coordinate systems". There are about a million ways of doing the right-hand rule. This is why you might see a group of physics students throwing gang signs while doing their homework. They're trying to remember which direction the magnetic field is headed.

Let's put this to use and place a rotated [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) into our scene. We will also position it nicely.
```cpp
Ogre::Entity* ogreEntity4 = mSceneMgr->createEntity("ogrehead.mesh");
 
Ogre::[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)* ogreNode4 = mSceneMgr->getRoot[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)()->createChild[`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)();
ogreNode4->setPosition(-84, 48, 0);
ogreNode4->roll(Ogre::Degree(-90));
ogreNode4->attachObject(ogreEntity4);
```
Compile and run your application. We should now have a rotated Ogre head in our scene.

![final-application](https://github.com/sushillouis/381/blob/main/tutorials/tutorial1/img/ogre-heads.png)

## The Ogre Environment
The library and configuration files for Ogre can be found in the 'bin' folder of your OgreSDK. You should use the debug files when building your application in debug mode.

### Libraries and Plugins
Ogre is divided into three shared library groups: main library, plugins, and third-party libraries.

### Main library
The main library group contains the Ogre library itself and the shared libraries it relies on. The Ogre library is contained within OgreMain.dll or libOgreMain.so depending on your platform. This library must be included in all of your Ogre applications. OgreMain.dll requires a few other libraries like cg.dll.

### Plugins
The second group of shared libraries are the plugins. Ogre pushes a good portion of its functionality into shared libraries so that they may be turned on or off easily. The core plugins that are included with Ogre have names that start with "Plugin_". You can also write your own plugins.

Ogre also uses plugins for the different render systems (such as OpenGL, DirectX, etc). These plugins start with "RenderSystem_". This is also so that you can add only the systems you will need. This can be useful if you write shaders that rely on a particular system, because you can simply remove the incompatible system so that the program won't try to run incorrect code. This also means you can write your own plugins if you want to extend Ogre into another render system.

### Third-party Plugins
The last major group contains third-party libraries and other general support libraries. Ogre is focused sharply on being a graphics rendering library. This group makes it easy to integrate external libraries to add things like physics, input, and GUI systems. These libraries are used together to form a full game development environment. You might find this piecemeal approach a little strange, but it is a very common design pattern in large software projects. It is harder to comprehend at first, but it is a much more flexible approach when you want to start building more complicated scenes.

The Ogre demos and SDK include some of these third-party libraries. The Open Input System is used to manage input events and distribute them to Ogre. This is contained in OIS.dll or libOIS.so. You can also make use of Cg, which is used by CgProgramManager. This library allows you to produce materials with custom shaders. There are other libraries (not included with Ogre) that offer functionality such as sound and physics.

### Testing vs Release
When you're building your application you can just leave every plugin activated. This will allow you to experiment with using them or not. But when you get ready to distribute a release build of your work, then you will want to deactivate any of the plugins you are not using.

## Configuration Files
Ogre uses several configuration files (*.cfg). They control things like which plugins are loaded and where your application will search for resource files. We will briefly introduce you to each of these files. You'll slowly read more about them as you progress through the tutorials as well.

### Plugin Configuration
plugins.cfg

This file tells Ogre which plugins to load. You modify this file when you want to load a different set of plugins. It is often most useful to simply "comment out" lines instead of removing them, because you never know when a stroke of inspiration will mean you want to reload some unused plugins. Here is some sample content:
```bash
# Plugin=RenderSystem_Direct3D9
# Plugin=RenderSystem_Direct3D10
# Plugin=RenderSystem_Direct3D11
Plugin=RenderSystem_GL
```
We have the three DirectX systems commented out, and an active line for OpenGL. On a windows system, you may have this reversed. You can see why it might be helpful not to delete unused lines, because then you have to try and remember whether it was RenderSystem_OpenGL or RenderSystem_GL.

You can also decide where Ogre looks for plugins by changing the 'PluginFolder' variable. You can use both absolute and relative paths, but you cannot use environment variables like $(OGRE_HOME). For example, if you have built Ogre from source on a linux machine, then you will need a line like this at the beginning of your file:
```bash
PluginFolder=/usr/local/lib/OGRE
```
By default, Ogre would have been looking in '/usr/lib/OGRE'. This is where it would be placed if you installed Ogre from a package manager. You may have to do something similar on Mac.

### Resource Configuration
resources.cfg

This file contains a list of the directories Ogre will use to search for resources. Resources include scripts, meshes, textures, GUI layouts, and others. You can also use both absolute and relative paths in this file, but you still cannot use environment variables. Ogre will not search subdirectories, so you have to manually enter them. Here is an example:
```bash
[General]
FileSystem=../media
FileSystem=../media/materials/scripts
FileSystem=../media/materials/textures
FileSystem=../media/models
```
Here is an example of a relative path being used and the need to list subdirectories. Including the '../media' directory did not automatically include the '../media/models' directory. This is so that Ogre doesn't get greedy and waste time loading up unneeded resources.

### Media Configuration
media.cfg

This file provides Ogre with more detailed information about some resources. It is unlikely that you will need to modify this file for quite a long time. More information can be found in the Ogre manual.

### Ogre Configuration
ogre.cfg

This file is generated by the Render Settings dialog that appears when you run your application. This file will be specific to your own setup. Do not distribute this file with your application. This file will contain your choices for things like screen resolution. Do not modify this file directly. Change the settings with the dialog and it will be automatically updated.

### Quake 3 Settings Configuration
quake3settings.cfg

This file is used by the BSP[`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html). You would only need this file if you were using that [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) (the tutorials will not). This should not be distributed with your application.

That covers all of the configuration files that Ogre manipulates directly. Ogre will look for these files in the same directory as your executable and it must find 'plugins.cfg', 'resources.cfg', and 'media.cfg' to function properly. Later tutorials will cover more of their use.

## Conclusion
You should now have a basic understanding of setting up an Ogre scene. This tutorial provided an introduction to three of the most important objects in Ogre: [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html), [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html), and [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html). These objects allow us to render and manipulate a scene filled with 3D objects.

An [`Entity`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_entity.html) represents anything that has an Ogre mesh. A [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html) is used to hold properties like location, scale, and rotation. It is also the anchor that attaches your Entities to your scene and allows them to be rendered on screen. Finally, The [`SceneManager`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_manager.html) is the object that orchestrates it all. It has methods that allow you to create Entities and [`SceneNode`](https://www.ogre3d.org/docs/api/1.9/class_ogre_1_1_scene_node.html)s and keep them organized within a complicated scene.

## Next
Basic Tutorial 2