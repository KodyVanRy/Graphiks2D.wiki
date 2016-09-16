# Graphiks2D #  

Graphiks2D is a library with the goal of making games easier to develop. Graphiks2D accomplishes this by handling a lot of the heavy work that every game uses, but not every developer wants to rewrite for every game.

Features for Menu creation

* Layouts (Linear and Relative)
* Button
* Editable Text Views
* Text Label
* Sliders

Along with all of these Views comes the joy of easily being able to implement a listener for events such as:

* OnClickListener
* OnValueChangedListener

To go along with all of the above no one wants to reinvent the wheel when it comes to implementing Animations to animate a view coming into the screen or a view leaving the screen. So we've taken care of this by adding:

* Rotation Animations
* Color Animations
* Movement Animations
* Scale Animations

To better help game developers all of these things are managed by the framework. No need to update each object. Simply add it to your World and go. As an added bonus you can build Menus straight in JSON. No more need to waste code to make a UI. 

Also now is the ability to let the framework handle all of your sprites. Simply extend GameObject and override update, then add that GameObject to your world, let the framework handle the rest!

Want to find out if two GameObjects are touching?
No worries with the built in CollisionDetection. Simple and easy.