Hello, in this part we will start work with graphics. Let's start with including some headers.
```
#include <Gui.h>
#include <Model.h>
#include <Camera.h>
#include <Light.h>
#include <Shape.h>
#include <Shader.h>
#include <Physics.h>
```
At this time, that's all we need for this game. First, we need to create a window. It's pretty easy to do.
```
int main()
{
	//Settings for SFML window
	sf::ContextSettings s;
	s.depthBits = 24;
	//////////////////////////
	
	float width = 1280, height = 720;
	
	//SFML window
	sf::RenderWindow w(sf::VideoMode(width, height), "SUPER ULTRA MEGA COOL GAME", sf::Style::Default, s);
	w.setFramerateLimit(60);
}
```
That's it! Now, since we are making a 3d game, we need to set up OpenGL. Let's create a new function.
```
void OpenGL_Setup(float w, float h)
{
	glEnable(GL_BLEND);
	glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
	glEnable(GL_DEPTH_TEST);
	glEnable(GL_ALPHA_TEST);
	glAlphaFunc(GL_NOTEQUAL, 0);
	glDepthMask(GL_TRUE);
	glMatrixMode(GL_PROJECTION);
	gluPerspective(45.f, w / h, 0.1, 50000.f);
	glEnable(GL_TEXTURE_2D);
	glEnable(GL_NORMALIZE);
	glEnable(GL_LIGHTING);
	
	glewInit();
}
```
Nice, now we need to call it in "int main()". After "w.setFramerateLimit(60);" write
```
OpenGL_Setup(width, height);
```
Now let's write the main loop
```
while (w.isOpen()) {
	sf::Event event;
	while (w.pollEvent(event)) {
		if (event.type == sf::Event::Closed) {
			w.close();
		}
		if ((event.type == sf::Event::KeyPressed) && (event.key.code == sf::Keyboard::Escape)) {
			w.close();
		}
	}
	glClear(GL_DEPTH_BUFFER_BIT | GL_COLOR_BUFFER_BIT);
	glMatrixMode(GL_MODELVIEW);
	glLoadIdentity();

	w.display();
}
```
Wow, window!!!