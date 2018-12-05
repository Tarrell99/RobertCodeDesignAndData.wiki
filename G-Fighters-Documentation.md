# G Fighters
| Robert Riley |
|----------|
| Matthew Williamson |
|s188039 |
| Code Design And Data|
## I. Requirements

### I. Descripation of Problem
- Name: G Fighters
- Problem Statement:N/A
- Problem Specifcations:N/A

### I. 2 Input Information
N/A
### I. 3 Output Information
Three circles are displayed in the window, one being user controlled. The the other two circles affect whether the user wins or loses.
### I 4 User Interface Information
The user use the arrow keys to control the sprite can
## II. Design
### II. 1 System Architecture
N/A
### II. 2 User interface
N/A
### II. 3 Object Information
- Class
- Name: Game
- Descripation: states up the game and draw function 
- Class Attributes: 
  - Name: Game::startup()
   - Descripation: starts up all game fuctions
   - Type: bool
   - Range: true 
  - Name: Game::shutdown()
   - Descripation: shuts down all the founction and closes the game
   - Type: void
   -** Range: N/A
  - Name: Game::update(float deltaTime)
   - Descripation: updates the pictur on the sceen in real time in acoudes with the cammas
   - Type: void
   - Range: N/A
- Name: Game::draw()
   - Descripation: draws the spite on the sceen
   - Type: void
   - Range: N/A;
  - Visibility:public
  ## III. Source Code
#pragma once

#include"Application.h"

#include"Player.h"

#include "Font.h"

#include "LinkedListExtended.h"



class Game : public aie::Application

{

public:



	Game();

	virtual ~Game();



	virtual bool startup() ;

	virtual void shutdown() ;



	virtual void update(float deltaTime);

	virtual void draw();



protected:





	float m_cameraX, m_cameraY;

	float m_timer;



	room* m_border;

	player* bob;



	vector2 circles[2];



	aie::Texture* bob_sprite_;



	linkedListExtended<vector2> circle_list;



	aie::Renderer2D* m_2dRenderer;

	aie::Font*			m_font;



};
#include "Game.h"



Game::Game()

{

}



Game::~Game()

{

}



bool Game::startup()

{

	circles[0].set(100 + 10, 70);

	circles[1].set(1000 + 100, 70);



	for (int i = 0; i < 2; i++)

		circle_list.insertFirst(circles[i]);



	m_2dRenderer = new aie::Renderer2D();



	bob_sprite_ = new aie::Texture("./textures/spritecan.png");



	m_font = new aie::Font("./font/consolas.ttf", 32);



	m_border = new room();



	bob = new player();



	m_cameraX = 0;

	m_cameraY = 0;

	m_timer = 0;

	return true;

}



void Game::shutdown()

{

	delete m_2dRenderer;

}



void Game::update(float deltaTime)

{

	bob->update(deltaTime, m_border);



	if (bob->get_x() < 200)

	{

		quit();

		std::cout << "You lose" << std::endl;

	}

	

	if (bob->get_x() > 1000)

	{

		quit();

		std::cout << "You Win" << std::endl;

	}

}



void Game::draw()

{

	clearScreen();



	m_2dRenderer->setCameraPos(m_cameraX, m_cameraY);



	m_2dRenderer->begin();



	m_2dRenderer->setUVRect((int(m_timer * 8) % 6) / 6.0f, 0.1f, 0.16f, 1.0f);

	m_2dRenderer->drawSprite(bob_sprite_ , bob->get_x(), bob->get_y(), 0, 0);



	//lose circle

	m_2dRenderer->setRenderColour(0, 1, 0);

	m_2dRenderer->drawCircle(circle_list.front().x, bob->get_y(), 50, 1);



	//win circle

	m_2dRenderer->setRenderColour(1, 0, 0);

	m_2dRenderer->drawCircle(circle_list.back().x, bob->get_y(), 50, 1);



	m_2dRenderer->end();

}