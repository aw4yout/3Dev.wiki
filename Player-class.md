So, in this part, we won't even touch on the graphics, we'll just implement a player class, in which we'll implement control and some physics. You can create 1 (only .h) or 2 (.h and .cpp) new files for player class (if you decide to create 2 files, don't forget to add .cpp file in "files" field in build.ibs!). If you've done all that, let's start writing code.
```
class Player
{
public:
	bool alive = true;

	Player(float x, float y, float z, float speed) : position(x, y, z), speed(speed), angle(0) {}
	
	void Move(float time)
	{
		if(col <= 0) //player in the air
		{
			position.y += dposition.y;
			dposition.y -= 0.04 * time; //gravity
		}
		
		else if(col >= 0.03) //player on the ground
		{
			position.y += col; //on top of the island
			//bouncing
			dposition.y /= -8 * time; 
			position.y += dposition.y;
			col = 0;
		}
		//moving
		position.x += dposition.x;
		position.z += dposition.z;
		//sliding
		if(col > 0) dposition.x -= dposition.x / 3 * time;
		if(col > 0) dposition.z -= dposition.z / 3 * time;
		
		//controls
		if (sf::Keyboard::isKeyPressed(sf::Keyboard::W))
		{
			dposition.x = sin(angle / 180 * pi) * (speed * time);
			dposition.z = cos(angle / 180 * pi) * (speed * time);
		}

		if (sf::Keyboard::isKeyPressed(sf::Keyboard::S))
		{
			dposition.x = -sin(angle / 180 * pi) * (speed * time);
			dposition.z = -cos(angle / 180 * pi) * (speed * time);
		}

		if (sf::Keyboard::isKeyPressed(sf::Keyboard::D))
		{
			dposition.x = sin((angle - 90) / 180 * pi) * (speed * time);
			dposition.z = cos((angle - 90) / 180 * pi) * (speed * time);
		}

		if (sf::Keyboard::isKeyPressed(sf::Keyboard::A))
		{
			dposition.x = sin((angle + 90) / 180 * pi) * (speed * time);
			dposition.z = cos((angle + 90) / 180 * pi) * (speed * time);
		}
		
		if (sf::Keyboard::isKeyPressed(sf::Keyboard::Space) && col > 0)
		{
			position.y += 0.05;
			dposition.y = 1.2;
		}
	}
	
	void SetPosition(float x, float y, float z)
	{
		position = sf::Vector3f(x, y, z);
	}
	
	void SetAngle(float angle)
	{
		this->angle = angle;
	}
	
	void SetCol(float col)
	{
		this->col = col;
	}
	
	sf::Vector3f GetPosition()
	{
		return position;
	}
	
	float GetAngle()
	{
		return angle;
	}
private:
	float col = 0;
	float angle;
	float speed;
	
	sf::Vector3f position, dposition;
};
```
Well, let's analyze what was written. By the name of the variables "bool alive" and "float speed", it's understandable why they are needed here. "float col" needed for collision, it shows how high the player must climb to get to the top of the surface. "float angle" - direction of movement, almost always equal to the angle of the camera. "sf::Vector3f position" - current player position (x, y, z). "sf::Vector3f dposition" stores the movement offset (dx, dy, dz). So, this is it! Next time we will make graphics for our game.