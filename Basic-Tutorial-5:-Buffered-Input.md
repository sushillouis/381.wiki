> **TUTORIAL INTRODUCTION** This tutorial will introduce the use of buffered input with OIS. Instead of asking for input information every frame, we will have callback methods defined that are called every time an input event occurs.

## Download this tutorial source code with git
```
cd ~/Downloads &&
git clone https://github.com/sushillouis/381 &&
cp -r 381/tutorials/tutorial5 . &&
rm -rf 381
```

## Prerequsites
This tutorial assumes that you already know how to set up an Ogre project and compile it successfully. This tutorial is part of the Basic Tutorials series and knowledge from the previous tutorials will be assumed.

![Image](https://github.com/sushillouis/381/blob/main/tutorials/tutorial5/img/img.png?raw=true)

## Setting Up the Scene
There is a 'tudorhouse.mesh' included in the Samples directory with Ogre, but the texture `fw12b.jpg` no longer seems to be included with Ogre installs so it needs to manually be added to your resources.cfg. We will include it with the source code for this tutorial.

After adding the mesh and texture to your project, you need to make sure this material entry is in one of your material scripts:
```mat
material Examples/TudorHouse
{
	technique
	{
		pass
		{
			texture_unit
			{
				texture fw12b.jpg
				tex_address_mode clamp
			}
		}
	}
}
```
Finally, you'll need to set up a basic scene for this tutorial. Compile and run this code. You should see the tutor house in front of you.

`TutorialApplication.h`
```cpp
#ifndef TUTORIALAPPLICATION_H
#define TUTORIALAPPLICATION_H
 
#include "BaseApplication.h"
 
class TutorialApplication : public BaseApplication
{
public:
  TutorialApplication();
  virtual ~TutorialApplication();
 
private:
  virtual void createScene();
  virtual bool frameRenderingQueued(const Ogre::FrameEvent& fe);
 
  Ogre::Real mRotate;
  Ogre::Real mMove;
  Ogre::SceneNode* mCamNode;
  Ogre::Vector3 mDirection;
 
};
 
#endif
```
`TutorialApplication.cpp`
```cpp
#include "TutorialApplication.h"
 
TutorialApplication::TutorialApplication()
  : mRotate(.13),
    mMove(250),
    mCamNode(0),
    mDirection(Ogre::Vector3::ZERO)
{
}
 
TutorialApplication::~TutorialApplication()
{
}
 
void TutorialApplication::createScene()
{
  mSceneMgr->setAmbientLight(Ogre::ColourValue(.2, .2, .2));
 
  Ogre::Entity* tudorEntity = mSceneMgr->createEntity("tudorhouse.mesh");
  Ogre::SceneNode* node = mSceneMgr->getRootSceneNode()->createChildSceneNode(
    "Node");
  node->attachObject(tudorEntity);
 
  Ogre::Light* light = mSceneMgr->createLight("Light1");
  light->setType(Ogre::Light::LT_POINT);
  light->setPosition(Ogre::Vector3(250, 150, 250));
  light->setDiffuseColour(Ogre::ColourValue::White);
  light->setSpecularColour(Ogre::ColourValue::White);
 
  mCamera->setPosition(0, -370, 1000);
 
}
 
bool TutorialApplication::frameRenderingQueued(const Ogre::FrameEvent& fe)
{
  bool ret = BaseApplication::frameRenderingQueued(fe);
 
  return ret;
}
 
// MAIN FUNCTION OMITTED FOR SPACE
```

## An Introduction to Buffered Input
In the previous tutorial, we used unbuffered input. For instance, every frame we checked the OIS::Keyboard instance to see if any keys were being held down. Thist tutorial will use buffered input. This approach involves registering a listener class to report input events directly. It is called buffered input because the events are fed into a buffer and then dispatched via the callback methods. Don't worry if this seems too abstract, we will give concrete examples soon that will help clarify things.

With buffered input we no longer have to devise a system for keeping track of whether a button was held down the previous frame. Instead, there are two separate input events that are fired: a key pressed event and a key released event. And each event carries information like what key was pressed or released.

It is important to know that OIS only allows one listener per Keyboard, Mouse, or Joystick object. This is done for performance reasons. If you try to register a second listener, then it will simply replace the first. If you need multiple objects to be notified of input events, then you should implement your own message dispatching system.

## The KeyListener and Interface
The listener class provided by OIS for the keyboard is called KeyListener(external link). It provides two pure virtual callback methods: keyPressed and keyReleased. Both of these functions take a single KeyEvent(external link) as a parameter. This object contains information about which key is being used.

You should add overrides of the KeyListener methods to your header and cpp file. Add the declaration to the private section.

`TutorialApplication.h`
```cpp
virtual bool keyPressed(const OIS::KeyEvent& ke);
virtual bool keyReleased(const OIS::KeyEvent& ke);
```
`TutorialApplication.cpp`
```cpp
bool TutorialApplication::keyPressed(const OIS::KeyEvent& ke) 
{ 
  return true; 
}
 
bool TutorialApplication::keyReleased(const OIS::KeyEvent& ke) 
{ 
  return true; 
}
```

## The MouseListener Interface
The listener class that OIS provides for the mouse is called MouseListener(external link). It is only slight more complex than the KeyListener. It contains two methods to check the status of mouse buttons: mousePressed and mouseReleased. It also has a third method called mouseMoved that is called whenever it detects an event caused by moving the mouse. The MouseEvent(external link) that is passed to these functions contains information about the relative movement of the mouse (how far it has moved since the last frame) and information about where the mouse is in absolute screen coordinates. You'll find situations where both pieces of information are useful.

Go ahead and add overrides for the MouseListener methods to your header and cpp file. Add the declaration to the private section as well. Do not compile your application yet. We've taken over some input management from BaseApplication and you'll be stuck with no way to move around or exit. We'll fix that soon.

`TutorialApplication.h`
```cpp
virtual bool mouseMoved(const OIS::MouseEvent& me);
virtual bool mousePressed(const OIS::MouseEvent& me, OIS::MouseButtonID id);
virtual bool mouseReleased(const OIS::MouseEvent& me, OIS::MouseButtonID id);
```
`TutorialApplication.cpp`
```cpp
bool TutorialApplication::mouseMoved(const OIS::MouseEvent& me) 
{ 
  return true; 
}
 
bool TutorialApplication::mousePressed(
  const OIS::MouseEvent& me, OIS::MouseButtonID id) 
{ 
  return true; 
}
 
bool TutorialApplication::mouseReleased(
  const OIS::MouseEvent& me, OIS::MouseButtonID id) 
{ 
  return true; 
}
```

## Setting Up SceneNodes For Camera Positioning
Now we are going to create two SceneNodes that we can attach the Camera to. This will allow us to toggle back and forth between the two viewpoints using buffered input. The first thing you should do is remove this line in createScene:
```cpp
mCamera->setPosition(0, -370, 1000);
```
We're now positioning the camera by attaching it to a SceneNode so this was no longer needed. Now we are going to build the SceneNodes. Add the following to createScene right after we create the Light:
```cpp
node = mSceneMgr->getRootSceneNode()->createChildSceneNode(
  "CamNode1", Ogre::Vector3(1200, -370, 0));
node->yaw(Ogre::Degree(90));
```
Here we have created a new SceneNode and reused the node variable to rotate it 90 degrees around the y-axis. The next thing we will do is assign our mCamNode pointer to our new SceneNode and attach our Camera to it. mCamNode will be used as our current SceneNode. We will move the pointer to another SceneNode based on keyboard input.
```cpp
mCamNode = node;
node->attachObject(mCamera);
```
This will mean our Camera will now start out at the position of the SceneNode it was just attached to. Now we want to create another SceneNode that we can move the Camera to.
```cpp
node = mSceneMgr->getRootSceneNode()->createChildSceneNode(
  "CamNode2", Ogre::Vector3(-500, -370, 1000));
node->yaw(Ogre::Degree(-30));
```
Now we have two "anchors" that we can attach the Camera to. Remember that the Camera won't just get placed at the position of the SceneNode, it will also inherit any transformations like rotations that have been applied to the node.

## Registering the Listeners
As with most listener classes, we need to register the KeyListener and MouseListener with their respective objects for them to work correctly. This is something that is already being done for us in BaseApplication. If you look at BaseApplication::createFrameListener, you will see these two calls:
```cpp
mMouse->setEventCallback(this);
mKeyboard->setEventCallback(this);
```
They register our class (which inherits from KeyListener and MouseListener) as the source of the callback methods. Since we aren't overriding BaseApplication::createFrameListener, this registration still happens in BaseApplication.

## Capturing Input State
OIS does not automatically capture the state of the keyboard and mouse every frame. We need to explicitly call the capture method to do this. This is another thing that is already being done by the tutorial framework. If you look at BaseApplication::frameRenderingQueued, you will see these two lines:
```cpp
mKeyboard->capture();
mMouse->capture();
```
These two calls fill the "buffers" with input information. This is why this method is referred to as buffered input. While we're here, you should also notice the line that makes sure mShutDown causes the application to exit:
```cpp
if (mShutdown) return false;
```
These are all things we would have to put in our own class if BaseApplication wasn't taking care of them for us. The Intermediate Tutorials no longer use the BaseApplication framework to help move you away from relying on code that is "behind the scenes". For now, just keep in mind that a lot of our functionality is still coming from BaseApplication. We are pointing it out here so things start to seem less mysterious. Also keep in mind that if we override one of the methods from BaseApplication, then we must remember to call the parent method so we continue to get the functionality from BaseApplication (like we are currently doing with frameRenderingQueued.

## Dealing With Input Events
We are now ready to develop our actual input code. The first thing we will do is allow the user to exit the application by pressing the escape key. Add the following to TutorialApplication::keyPressed:
```cpp
switch (ke.key)
{
case OIS::KC_ESCAPE: 
  mShutDown = true;
  break;
default:
  break;
}
```
When the keyPressed method is called by the listener, the KeyEvent reference that we have stored in ke will contain a member called key. We can use its value to determine which key was pressed. We will use a switch statement that tests for the key code associated with the escape key. The OIS namespace defines a series of key code constants that all start with the prefix "KC_". When we discover the escape key has been pressed, then we simply set our shutdown flag to true. BaseApplication::frameRenderingQueued will then return false next frame and the application will exit as we wanted.

If you compile your application now, you won't be able to move the Camera, but you should be able to exit by pressing escape.

## Changing Viewpoints
Next we are going to allow the user to jump between SceneNodes by pressing 1 or 2 on the keyboard. Add the following to the switch statement we just set up in keyPressed:
```cpp
case OIS::KC_1:
  mCamera->getParentSceneNode()->detachObject(mCamera);
  mCamNode = mSceneMgr->getSceneNode("CamNode1");
  mCamNode->attachObject(mCamera);
  break;
 
case OIS::KC_2:
  mCamera->getParentSceneNode()->detachObject(mCamera);
  mCamNode = mSceneMgr->getSceneNode("CamNode2");
  mCamNode->attachObject(mCamera);
  break;
```
This will detach the Camera and reattach it whenever these keys are pressed. Compile your application. You should be able to change viewpoints. The only other thing you can do is press escape to exit.

## Camera Movement
Now we will add Camera movement back into our application. We are going to do this by using mDirection as a velocity vector. Whenever the user presses the W key we will set the velocity vector's z component to equal -mMove. This is because the Camera's default orientation is facing in the negative direction down the z-axis. We will apply the same logic to all of the different directions the user could move. Add the following to the switch statement in keyPressed that we've been working with:
```cpp
case OIS::KC_UP:
case OIS::KC_W:
    mDirection.z = -mMove;
    break;
 
case OIS::KC_DOWN:
case OIS::KC_S:
    mDirection.z = mMove;
    break;
 
case OIS::KC_LEFT:
case OIS::KC_A:
    mDirection.x = -mMove;
    break;
 
case OIS::KC_RIGHT:
case OIS::KC_D:
    mDirection.x = mMove;
    break;
 
case OIS::KC_PGDOWN:
case OIS::KC_E:
    mDirection.y = -mMove;
    break;
 
case OIS::KC_PGUP:
case OIS::KC_Q:
    mDirection.y = mMove;
    break;
```
You might want to take a moment to convince yourself this aims the vector in the right directions. The next thing we need to do is return a component to zero if the key is released. Add the following to keyReleased:
```cpp
switch (ke.key)
{
case OIS::KC_UP:
case OIS::KC_W:
    mDirection.z = 0;
    break;
 
case OIS::KC_DOWN:
case OIS::KC_S:
    mDirection.z = 0;
    break;
 
case OIS::KC_LEFT:
case OIS::KC_A:
    mDirection.x = 0;
    break;
 
case OIS::KC_RIGHT:
case OIS::KC_D:
    mDirection.x = 0;
    break;
 
case OIS::KC_PGDOWN:
case OIS::KC_E:
    mDirection.y = 0;
    break;
 
case OIS::KC_PGUP:
case OIS::KC_Q:
    mDirection.y = 0;
    break;
 
default:
    break;
}
return true;
```
This switch is just like the one we were using in keyPressed. All of this code has only built the velocity vector we needed. Now we have to translate the Camera's current SceneNode based on this vector so that the Camera actually moves. Add the following to frameRenderingQueued right after we call the BaseApplication method:
```cpp
mCamNode->translate(mDirection * fe.timeSinceLastFrame, Ogre::Node::TS_LOCAL);
```
You should recognize our use of the local transformation space from the past tutorial. This coordinate frame stays attached to mCamNode, so the negative z-axis will always point forwards in this transformation space. This is crucial to our method. You should also notice the method we used to smooth out the Camera's movement by scaling it based on the time that has passed since the last frame. If any of this is unclear, then refer to Basic Tutorial 4.

Compile and run your application. We can now move the Camera using the keyboard again, but we've done it all using the buffered input system. Try moving the Camera and then jumping to the other SceneNode and back again. Notice that you return to the place you moved the SceneNode. It does not "reset" because when we are actually translating the Camera by using the SceneNode it is attached to. The SceneNode is not just a stationary place-holder.

## Toggling a Light With Buffered Input
We will now add in some mouse functionality. We will start by toggling the scene's light on and off like we did in the last tutorial. This will be a very similar process to what we've just done with the keyboard. It might seem strange, but the MouseEvent does not contain information about what button was pressed. Instead we have a second parameter that holds a MouseButtonID. This is what we will use in the switch to determine what button was pressed. Add the following to mousePressed:
```cpp
switch (id)
{
case OIS::MB_Left:
  Ogre::Light* light = mSceneMgr->getLight("Light1");
  light->setVisible(!light->isVisible());
  break;
 
default:
  break;
}
```
The first thing we do is get a pointer to the light we created for our scene. Then we toggle the Light's visibility when the left mouse button is pressed. Compile and run your application. That's all there is to it!

## Using the Mouse for Camera Movement
The last thing we are going to do is add back the ability to rotate the camera using the mouse. We will bind the right mouse button to this "mouse look mode". Every time the mouse is moved, we will check to see if the right mouse button is held down. If it is, then we will rotate the Camera based on the relative movement of the mouse. The relative movement values are contained in a member of our MouseEvent called state. This member contains an X and Y member. These members contain a value called rel that contains the relative movement and a value called abs that contains the absolute position of the cursor.

Add the following to mouseMoved:
```cpp
if (me.state.buttonDown(OIS::MB_Right))
{
  mCamNode->yaw(Ogre::Degree(-mRotate * me.state.X.rel), Ogre::Node::TS_WORLD);
  mCamNode->pitch(Ogre::Degree(-mRotate * me.state.Y.rel), Ogre::Node::TS_LOCAL);
}
```
Compile and run your application. You should now be able to look around freely when holding down the right mouse button. The yaw and pitch calls are mildly complicated. You should look at them and make sure you understand how they work. In particular, why is mRotate negative for both calls, and why are we using the world transformation space for yaw, but the local transformation space for pitch?

## Other Input Systems
There are other input systems available that work well with Ogre. One of the more popular options is SDL. SDL provides cross-platform windowing/input systems and game controller input. To begin working with SDL's joystick system, we would wrap our application's go method with calls to SDL_Init and SDL_Quit.
```cpp
SDL_Init(SDL_INIT_JOYSTICK | SDL_INIT_NOPARACHUTE);
SDL_JoystickEventState(SDL_ENABLE);
 
app.go();
 
SDL_Quit();
```
To setup a joystick, we would call SDL_JoystickOpen with the joystick number as parameter (0, 1, 2...).
```cpp
SDL_Joystick* mJoystick;
mJoystick = SDL_JoystickOpen(0);
 
if (mJoystick == NULL)
  // No joystick found
```
If SDL_JoystickOpen returns NULL, then there was a problem loading the joystick. This often means the requested joystick doesn't exist. You can check SDL_NumJoysticks to see how many joysticks were recognized. You also need to close the joystick when you're done with it.
```cpp
SDL_JoystickClose(mJoystick);
```
To use the joystick, we call SDL_JoystickGetButton and SDL_JoystickGetAxis. Here is a snippet of movement code that uses these SDL methods:
```cpp
SDL_JoystickUpdate();
 
mTrans.z += evt.timeSinceLastFrame * mMoveAmount * SDL_JoystickGetAxis(mJoystick, 1) / 32767;
mTrans.x += evt.timeSinceLastFrame * mMoveAmount * SDL_JoystickGetAxis(mJoystick, 0) / 32767;
 
xRot -= evt.timeSinceLastFrame * mRotAmount * SDL_JoystickGetAxis(mJoystick, 3) / 32767;
yRot -= evt.timeSinceLastFrame * mRotAmount * SDL_JoystickGetAxis(mJoystick, 2) / 32767;
```
The mTrans variable is used with the SceneNode::translate method to move Camera later in the code. xRot and yRot were used in similar ways. SDL_JoystickGetAxis returns a value between -32767 and 32767. In this snippet, the value is scaled to fit between -1 and 1 to match up with Ogre's coordinate system.

## Conclusion
This tutorial has covered the basic of buffered input with OIS. This input method does not rely on asking directly for the state of an input device whenever it is needed. Instead, it uses a listener system to "callback" to methods that were defined to deal with the input events. The system is called buffered input, because it fills a buffer with input events and then delivers them via the callbacks.

We also mentioned that OIS is not the only option for input with Ogre. The reason why Ogre is kept strictly to a graphics engine is so that you can make your own choices about what other systems to use in your application. Another popular choice for input is the Simple DirectMedia Layer (SDL)(external link). This is a widely-used and very stable library that provides simple access to audio, keyboard, mouse, and joystick. It also provides access to OpenGL for rendering graphics, but it does not render 3D.

## Next
[Basic Tutorial 6](https://github.com/sushillouis/381/wiki/Basic-Tutorial-6:-A-Full-Ogre-Application)