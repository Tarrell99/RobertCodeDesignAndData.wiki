
# Binary Tree
| Robert Riley |
|----------|
| Matthew Williamson |
|s188039 |
| Code Design And Data|
## I. Requirements

### I. Descripation of Problem
- Name: Binary Tree
- Problem Statement:For this exercise you must create a binary tree class, plus a small application to test your implementation.
  
- Problem Specifcations:Binary Tree class must include functions for inserting a new value, finding a value, and removing a value from the tree.

### I. 2 Input Information
N/A
### I. 3 Output Information
The console will display any and all nodes you insert and will remove any nodes you choose to remove
## II. Design
### II. 1 System Architecture
Class TreeNode
+ TreeNode(int value)
 - bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent)
+ bool isEmpty() const
+ void insert(int a_nValue)
+ void remove(int a_nValue)
+ TreeNode* find(int a_nValue)
### II. 2 User interface
+ The user must use the button menu to insert chosen values
+ The user must use the button menu to delete chosen values
+ The user must use the button menu to find chosen values
### II. 3 Object Information
- Class
- Name: TreeNode
- Description: The nodes that make up the binary tree
- Base Class: N/A
+ Class Attributes: 
- Name: m_value 
- Description: The value inserted inside the Tree node
- Type: int
- Range: any integer value
+ Name: m_left 
- Description: The left of the current node
- Type: TreeNode*
- Range: The node to the left of the current node
+ Name: m_Right 
- Description: The right of the current node
- Type: TreeNode*
- Range: The node to the right of the current node
- Class Operations: N/A
Class
+ Name: BinaryTree
- Description: The tree made up of nodes
- Base Class: N/A
+ Class Attributes: 
+ Name: m_pRoot 
- Description: It is the root of all the nodes
- Type: TreeNode*
- Range: any integer value
+ Class Operations: 
- prototype: bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent) 
- Description: is used to find a specific node
- Pre-Conditions: 
a node is created and in the tree
- Post-Conditions: 
find the node
- Visibility: Private
- prototype: bool isEmpty() const 
- Description: see if the tree is empty
- Pre-Conditions: 
a tree is created
- Post-Conditions: 
returns true if tree is empty
- Visibility: Public
- prototype: void insert(int a_nValue) 
- Description: inserts node
- Pre-Conditions: 
node is in tree
- Post-Conditions: 
inserts specified node
- Visibility: Public
- prototype: void remove(int a_nValue) 
- Description: removes node
- Pre-Conditions: 
node is in tree
- Post-Conditions: 
removes specified node
- Visibility: Public
- prototype: TreeNode* find(int a_nValue) 
- Description:
- Pre-Conditions:
- Post-Conditions:
- Visibility: Public
 
  ## III. Source Code
#include "BinaryTree.h"



BinaryTree::BinaryTree()

{

}



BinaryTree::~BinaryTree()

{

}



bool BinaryTree::isEmpty() const

{

	if ( m_pRoot == nullptr)

	return true;



	else

	{

		return false;

	}

}



void BinaryTree::insert(int a_nValue)

{

	if (m_pRoot->getData == m_pRoot)

	{

		m_pRoot == nullptr;

	}



	if (m_pRoot->getData < m_pRoot)

	{

		m_pRoot->setLeft;

	}



	if (m_pRoot->getData > m_pRoot)

	{

		m_pRoot->setRight;

	}

}



void BinaryTree::remove(int a_nValue)

{

	BinaryTree* pointer1;

	BinaryTree* pointer2;

	BinaryTree* pointer3;

	BinaryTree* pointer4;

	BinaryTree* pointer5;

	BinaryTree* pointer6;







}



TreeNode * BinaryTree::find(int a_nValue)

{

	



	return m_pRoot;

}



void BinaryTree::draw(aie::Renderer2D * renderer, TreeNode * selected)

{

	draw(renderer, m_pRoot, 640, 680, 640, selected);

}



bool BinaryTree::findNode(int a_nSearchValue, TreeNode ** ppOutNode, TreeNode ** ppOutParent)

{

	

		return false;

}



void BinaryTree::draw(aie::Renderer2D * renderer, TreeNode * pNode, int x, int y, 

	int horizontalSpacing, TreeNode * selected)

{

	horizontalSpacing /= 2;

	if (pNode) 

	{

		if (pNode->hasLeft()) 

		{

			renderer->setRenderColour(1, 0, 0);

			renderer->drawLine(x, y, x - horizontalSpacing, y - 80);

			draw(renderer, pNode->getLeft(), x - horizontalSpacing,

				y - 80, horizontalSpacing, selected);

		}

		if (pNode->hasRight())

		{

			renderer->setRenderColour(1, 0, 0);

			renderer->drawLine(x, y, x + horizontalSpacing, y - 80);

			draw(renderer, pNode->getRight(), x + horizontalSpacing,

				y - 80, horizontalSpacing, selected);

		}

		pNode->draw(renderer, x, y, (selected == pNode));

	}

}
#pragma once

#include"TreeNode.h"

class BinaryTree

{

	struct Node;

public:

	BinaryTree();

	~BinaryTree();

	bool isEmpty()const;

	void insert(int a_nValue);

	void remove(int a_nValue);

	TreeNode* find(int a_nValue);

	void draw(aie::Renderer2D* renderer, TreeNode* selected = nullptr);

	



private:

	bool findNode(int a_nSearchValue, TreeNode** ppOutNode, TreeNode** ppOutParent);

	void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y, int horizontalSpacing, TreeNode* selected = nullptr);



	TreeNode* m_pRoot;

};
#include "Font.h"

#include"TreeApplication.h"

#include "Input.h"

#include "Texture.h"

#include"ImGui.h"

aie::Font* g_systemFont = nullptr;



TreeApplication::TreeApplication()

{

}



TreeApplication::~TreeApplication()

{

}



bool TreeApplication::startup()

{

	m_2dRenderer = new aie::Renderer2D();

	g_systemFont = new aie::Font("./front/consolas.ttf", 32);

	return true;

}



void TreeApplication::shutdown()

{

	delete m_font;

	

	delete m_2dRenderer;

}



void TreeApplication::update(float deltaTime)

{

	aie::Input* input = aie::Input::getInstance();



	static int value = 0;

	ImGui::InputInt("Value", &value);



	if (ImGui::Button("Insert", ImVec2(50, 0)))

	{

		m_binaryTree.insert(value);

		m_selectedNode = m_binaryTree.find(value);

	}

	if (ImGui::Button("Remove", ImVec2(50, 0)))

	{

		m_binaryTree.remove(value);

	}

	if (ImGui::Button("Find", ImVec2(50, 0)))

	{

		m_selectedNode = m_binaryTree.find(value);

	}

	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))

		quit();

}



void TreeApplication::draw()

{

	clearScreen();



	m_2dRenderer->begin();



	m_binaryTree.draw(m_2dRenderer, m_selectedNode);



	m_2dRenderer->drawText(g_systemFont, "Press ESC to quit", 0, 0);



	m_2dRenderer->end();

}
#pragma once

#include "Renderer2D.h"

#include"BinaryTree.h"

#include"Application.h"

class TreeApplication : public aie::Application

{

public:

	TreeApplication();

	virtual ~TreeApplication();



	virtual bool startup();

	virtual void shutdown();



	virtual void update(float deltaTime);

	virtual void draw();



protected:



	aie::Renderer2D*	m_2dRenderer;

	BinaryTree m_binaryTree;

	TreeNode* m_selectedNode;

	aie::Font*			m_font;



};
#include "TreeNode.h"



extern aie::Font* g_systemFont = nullptr;



TreeNode::TreeNode(int value)

{

}



TreeNode::~TreeNode()

{

}





void TreeNode::draw(aie::Renderer2D * renderer, int x, int y, bool selected)

{

	static char buffer[10];

	sprintf(buffer, "%d", m_value);

	renderer->setRenderColour(.5, .5, 0);

	renderer->drawCircle(x, y, 30);



	if (selected == true)

	{

		renderer->setRenderColour(.5, .5, 0);

	}

	else 

	{

		renderer->setRenderColour(0, 0, 0);

	}

	renderer->drawCircle(x, y, 28);



	renderer->setRenderColour(1, 1, 1);

	renderer->drawText(g_systemFont, buffer, x - 12, y - 10);

}
#pragma once

#include<iostream>

#include"Renderer2D.h"

class TreeNode

{

public:

	TreeNode(int value);

	~TreeNode();

	

	bool hasLeft() { return (m_left != nullptr); }

	bool hasRight() { return(m_right != nullptr); }



	int getData() { return m_value; }

	TreeNode* getLeft() { return m_left; }

	TreeNode* getRight() { return m_right; }



	void setData(int value) { m_value = value; }

	void setLeft(TreeNode* node) { m_left = node; }

	void setRight(TreeNode* node) { m_right = node; }



	void draw(aie::Renderer2D*, int x, int y, bool selected = false);



	

private:

	// this could also be a pointer to another object if you like

	int m_value;



	// node's children

	TreeNode* m_left;

	TreeNode* m_right;

	

};
#include "TreeApplication.h"



int main() {

	

	// allocation

	auto app = new TreeApplication();



	// initialise and loop

	app->run("AIE", 1280, 720, false);



	// deallocation

	delete app;



	return 0;

}

