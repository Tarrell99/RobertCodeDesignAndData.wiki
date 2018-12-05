# link List
| Robert Riley |
|----------|
| Matthew Williamson |
|s188039 |
| Code Design And Data|
## I. Requirements
### I. Descripation of Problem
-** Name: Link List

-**Problem Statement:You are tasked with creating a Linked List class, complete with Iterators.

-** Problem Specifcations:The class must implement a Linked List and support the following methods.

insertfront(value) - add a new value to the front of the list

insertBack(value) - add a new value to the end of the list

insert(iterator, value) - add a new value one-past the specified iterator location

begin() - return an iterator to the first element

end() - return an iterator to a null element

first() - return the first elements by value, assert if no elements

last() - return the last elements by value, asset if no elements

length() - tells how many nodes are in the list

erase(iterator) - remove an element by its iterator

(value) - remove all elements with matching value

empty() - return a Boolean, true if the list
 is empty, false otherwise

clear() - remove all elements from the list

### I. 2 Input Information
N/A
### I. 3 Output Information
 it will show three numbers 47 500 4747
## II. Design
### II. 1 System Architecture

Templated<Type> struct nodeType
Type info;
nodeType<Type> *
Templated<Type> Class Iterator
- nodeType <Type> 
+ Iterator()
+ Iterator(nodeType<Type> *)
+ Type operator *()
+ Iterator<Type> operator ++()
+ bool operator ==(const Iterator<Type>&) const
+ bool operator !=(const Iterator<Type>&) const
Templated<Type> Class LinkedList
- void copyList(const LinkedList<Type>&)
+ int mCount
+ nodeType<Type> *
+ nodeType<Type> *
+ const LinkedList<Type>& operator =(const LinkedList<Type>&)
+ void initalizeList()
+ bool isEmptyList() const
+ void print() const
+ int length() const
+ void destroyList()
+ Type front() const
+ Type back() const
+ virtual bool search(const Type&) const = 0
+ virtual void insertFirst(const Type&) = 0
+ virtual void insertLast(const Type&) = 0
+ virtual void deleteNode(const Type&) = 0
+ Iterator<Type> begin()
+ Iterator<Type> end()
+ LinkedList()
+ LinkedList(const LinkedList<Type>&)
+ ~LinkedList()
Templated<Type> Class Unordered Linked List : LinkedList
+ bool search(const Type&) const override
+ void insertFirst(const Type&) override
+ void insertLast(const Type&) override
+ void deleteNode(const Type&) override
int main()
### II. 2 User interface
### II. 3 Object Information

+ Struct Templated
+ Name: nodeType
+ Description: Templated Node
+ Struct Attributes: 
+ Name: info
+ Description: Holds the data of a node
+ Type: Template
+ Range: Any Template value
+ Name: nodeType *next
+ Description: Is the current nodes next
+ Type: Template
+ Range: Its self +1
  * Class Templated
* Name: Iterator
* Description: This is the Linked List Iterator
* Base Class: N/A
* Class Attributes: 
* Name: nodeType<Type> *current 
* Description: The current node
* Type: nodeType
* Range: The chosen node

+ Class Operations: 
 * prototype: Iterator()
* Description: Default constructor
* Pre-Conditions: 
Iterator is created
* Post-Conditions: 
The Iterator is pointing at a node
* Visibility: Public
+ prototype: Iterator(nodeType<Type>*)
* Description: Default constructor taking argument of nodeType
* Pre-Conditions: 
Iterator is created
* Post-Conditions: 
The Iterator is pointing at a specific node
* Visibility: Public
* prototype: Type operator *();
* Description: Pointer overload
* Pre-Conditions: 
Iterator created
* Post-Conditions: 
Points at Iterator
* Visibility: Public
* prototype: Iterator<Type> operator ++()
* Description: Incrementaion overload
* Pre-Conditions: 
Iterator created
* Post-Conditions: 
Increments Iterator
* Visibility: Public
* prototype: bool operator ==(const Iterator<Type>&) const
* Description: equal overload
* Pre-Conditions: 
Iterator created
* Post-Conditions: 
compares Iterator for eqaulity
* Visibility: Public
* prototype: bool operator !=(const Iterator<Type>&) const;
* Description: not equal overload
* Pre-Conditions: 
Iterator created
* Post-Conditions: 
compares Iterator for ineqaulity
* Visibility: Public
Class Templated
* Name: Linked List
* Description: A templated list
* Base Class: N/A
* Class Attributes: 
* Name: int mCount 
* Description tell how many nodes are in the list
* Type: integer
* Range: Any interger value
* Name: nodeType<Type> *first 
Description The first node in the list
* Type: nodeType
* Range: Any nodeType
* Name: nodeType<Type> *last 
Description The last node in the list
* Type: nodeType
* Range: Any nodeType
* Class Operations: 
* prototype: void copyList(const LinkedList<Type>&)
* Description:copies list to another list
+ Pre-Conditions: 
other list exist
+ Post-Conditions: 
other list now has copyed lists' nodes
* Visibility: Private
* prototype: const LinkedList<Type>& operator = (const LinkedList<Type>&)
* Description: assigns list values to another list (used for copy method) 
* Pre-Conditions: 
other list exist
* Post-Conditions: 
list is now assigned the other list
* Visibility: Public
* prototype: void initializeList()
* Description: Initilalizes the list
* Pre-Conditions: 
list is created
* Post-Conditions: 
first and last are set to null and mCount to 0
* Visibility: Public
* prototype: bool isEmptyList() const
* Description: checks to see if the list is empty
* Pre-Conditions: 
List is created
* Post-Conditions: 
returns true id the list is empty
* Visibility: Public
* prototype: void print() const
* Description: prints list nodes info to console
* Pre-Conditions: 
List is created with nodes
* Post-Conditions: 
values on console
* Visibility: Public
* prototype: int length() const
* Description: check the length of the list
* Pre-Conditions: 
List created
* Post-Conditions: 
returns integer value of number of list nodes
Visibility: Public
* prototype: void destroyList()
* Description: deletes the list
* Pre-Conditions: 
List created
* Post-Conditions: 
List deleted
* Visibility: Public
* prototype: Type front() const
* Description: returns the first node
* Pre-Conditions: 
List is created
* Post-Conditions: 
returns the first node
* Visibility: Public
* prototype: Type back() const
* Description: returns the last node
* Pre-Conditions: 
List created
* Post-Conditions: 
returns last node
 * Visibility: Public
* prototype: virtual bool search(const Type&) const = 0
* Description: searches for a specific node
* Pre-Conditions: 
Nodes in a unorderedLinkedList created
* Post-Conditions: 
returns true if node is found
* Visibility: Public
* prototype: virtual void insertFirst(const Type&) = 0
* Description: puts a node in first position of list
* Pre-Conditions: 
unorderedLinkedList created
* Post-Conditions: 
puts node in first position
* Visibility: Public
* prototype: virtual void insertLast(const Type&) = 0
* Description: puts a node in last position of list
* Pre-Conditions:
unorderedLinkedList created
* Post-Conditions: 
puts node in last position
* Visibility: Public
* prototype: virtual void deleteNode(const Type&) = 0
* Description: deletes chosen node
* Pre-Conditions: 
Nodes in a unorderedLinkedList created
* Post-Conditions: 
delets selected node
* Visibility: Public
* prototype: Iterator<Type> begin()
* Description: shows start to end of the list
Pre-Conditions: 
List created
* Post-Conditions: 
shows full list
* Visibility: Public
* prototype: Iterator<Type> end()
* Description: only shows the end of the list
* Pre-Conditions: 
List created
* Post-Conditions: 
show end of list
* Visibility: Public
* prototype: LinkedList()
* Description: Default constructor
* Pre-Conditions: 
List created
* Post-Conditions: 
N/A
* Visibility: Public
* prototype: LinkedList(const LinkedList<Type>&)
* Description: Constructor with argument
* Pre-Conditions: 
List created
* Post-Conditions:
List created with other list values
* Visibility: Public
* prototype: ~LinkedList()
* Description: Destructor
* Pre-Conditions: 
List created
* Post-Conditions: 
N/A
* Visibility: Public
Class Templated
* Name: Unordered Linked List
* Description: Defines virtual methods but still a templated list
* Base Class: LinkedList
* Class Operations: 
* prototype: bool search(const Type&) const override
* Description: searches for a specific node
* Pre-Conditions: 
Nodes in a unorderedLinkedList created
* Post-Conditions: 
returns true if node is found
* Visibility: Public
* prototype: virtual void insertFirst(const Type&) override
* Description: puts a node in first position of list
* Pre-Conditions: 
unorderedLinkedList created
* Post-Conditions: 
puts node in first position
* Visibility: Public
* prototype: virtual void insertLast(const Type&) override
* Description: puts a node in last position of list
* Pre-Conditions: 
unorderedLinkedList created
* Post-Conditions: 
puts node in last position
* Visibility: Public
* prototype: virtual void deleteNode(const Type&) override
* Description: deletes chosen node
* Pre-Conditions: 
Nodes in a unorderedLinkedList created
* Post-Conditions: 
delets selected node
  + Visibility: Public
  ## III. Source Code
#pragma once

#include"NodeType.h"

template<class Type>

class linkedListIterator

{

private:

	nodeType<Type>* current;



public:

	linkedListIterator();//counstor 

	linkedListIterator(nodeType<Type>*);// counstor where set curnt to node 

	Type operator*();// derues returns something

    linkedListIterator<Type> operator++();// move the  thing

	bool operator == (const linkedListIterator<Type>&) const;// combares to see if its ==

	bool operator != (const linkedListIterator<Type>&) const;// opustof last one

};



//////////////////////////////////////////////////////////////////////////////



template<class Type>

 linkedListIterator<Type>::linkedListIterator()

{ // what the current is pointing at.

	 current = nullptr;

}



template<class Type>

 linkedListIterator<Type>::linkedListIterator(nodeType<Type>* Node)

{

	 current = Node;

}



template<class Type>

 Type linkedListIterator<Type>::operator*()

{

//current->info what i need to return.

		 return current->info;

}



template<class Type>

 linkedListIterator<Type> linkedListIterator<Type>::operator++()

{

	

	 current = current->link;

	 return *this;

}



template<class Type>

 bool linkedListIterator<Type>::operator==(const linkedListIterator<Type>& Node) const

{

	 if (this->current == Node.current)

	 {

		 return true;

	 }

	 else 

	 {

		 return false;

	 }

}



template<class Type>

 bool linkedListIterator<Type>::operator!=(const linkedListIterator<Type>& Node) const

{

	 if ( this.current != Node.current )

	 {

		 return true;

	 }

	 else

	 {

		 return false;

	 }

}
#pragma once

#include "Iterator.h"

template<class Type>

class linkList

{

protected:

	int count;

	nodeType<Type>* first;

	nodeType<Type>* last;



public:

	const linkList<Type>& operator = (const linkList<Type>&);// making both the of the sides = by setting themto each other. 

	void initializeList();// set the member verble to something 

	bool isEmptyList() const;// return the count to 0 if the list is empty

	void print() const;// print all vale in each node

	int length() const;// tells how many nodes are in the list

	void destroyList();// delitlet all the nodes in the list

	Type front() const;//returns the value of the first node

	Type back() const;// returns the value of the last node

	virtual bool search(const Type&) const = 0;// returns if any of the armuts are in the nodes 

	virtual void insertFirst(const Type&) = 0;// inserts the node in the beging of the list

	virtual void insertLast(const Type&) = 0;// inserts the node in the end of the list

	virtual void deletNode(const Type&) = 0;// delet one node with the arugment in it

	linkedListIterator<Type> begin();

	linkedListIterator<Type> end();

	linkList();

	linkList(const linkList<Type>&); 



private:

	void copyList(const linkList<Type>&);// function to make information from one list to a other

};



//////////////////////////////////////////////////////////////////



template<class Type>

const linkList<Type>& linkList<Type>::operator=(const linkList<Type>& copyNodeList)

{

	this->copyList(copyNodeList);

	return*this;

}



template<class Type>

void linkList<Type>::initializeList()

{

	first->nullpter;

	last->nullpter;

	count = 0;

}



template<class Type>

bool linkList<Type>::isEmptyList() const

{

	if (first == NULL && last == NULL)

	{

		return true;

	}

	else

	{

		return false;

	}

}



template<class Type>

void linkList<Type>::print() const

{

	nodeType<Type>* printMe = this->first;

	while (printMe != nullptr)

	{

		std::cout << printMe->info << std::endl;

		printMe = printMe->link;

		

	}

}



template<class Type>

int linkList<Type>::length() const

{

	return  count;

}



template<class Type>

void linkList<Type>::destroyList()

{

	nodeType<Type>* destroy = this->first;

	while (destroy = destory->link)

	{

		delete destroy->link;

		delete first->info && delete last->info;

	}

}



template<class Type>

Type linkList<Type>::front() const

{

	return first->link;

}



template<class Type>

Type linkList<Type>::back() const

{

	return last->link;

}



 template<class Type>

 linkedListIterator<Type> linkList<Type>::begin()

 {

	 return first->info;

 }



 template<class Type>

 linkedListIterator<Type> linkList<Type>::end()

 {



	 return last->info;

 }



 template<class Type>

 linkList<Type>::linkList()

{

	 first = nullptr;

	 last = nullptr;

}



template<class Type>

 linkList<Type>::linkList(const linkList<Type>&)

{

	 count = 0;

}



template<class Type>

 void linkList<Type>::copyList(const linkList<Type>& list)

{

	 nodeType<Type>* copyTheNodes;

	 while (copyTheNodes != nullptr)

	 {

		 insertFirst(list);

	 }

	 destroyList();

}
#pragma once

#include <iostream>



template<class Type>

struct nodeType

{

	Type info;

	nodeType<Type>* link;

};
#pragma once

#include"LinkList.h"





template<class type>

class linklistEX : public linkList<type>

{

public:

	bool search(const type&) const;

	void insertFirst(const type&);

	void insertLast(const type&);

	void deletNode(const type&);



};

//////////////////////////////////////////////////////////////////////

template<class type>

 bool linklistEX<type>::search(const type & found) const

{

	 nodeType<type>* Lookfor = this->first;

	 if (Lookfor->info == found)

	 {



		 return true;

	 }

	 else

	 {

		 while (Lookfor->info != found )

		 {

			 Lookfor = Lookfor->link;

		 }

		 return false;

	 }

}



template<class type>

 void linklistEX<type>::insertFirst(const type &firstNode)

{

	 nodeType<type>* pointer = new nodeType<type>;

	 pointer->info = firstNode;

	 pointer->link = this->first;

	 this->first = pointer;

}



template<class type>

 void linklistEX<type>::insertLast(const type & lastNode)

{

	 nodeType<type>* pointer2 = new nodeType<type>;

	 pointer2->info = lastNode;

	this->last->link = pointer2;

	 this->last = this->last->link;

 

}



template<class type>

 void linklistEX<type>::deletNode(const type & noNode)

{

	 // when the function is called check to see if the noNode type is == to one of the nodetypes and 

	 // delet that node.

	 nodeType<type>* Head = this->first;

	 nodeType<type>* Tell = Head;

	 

	 if (Head->info == noNode)

	 {

		 Tell = Tell->link;

		 

	 }

	 else

	 {

		 while (Tell == Head)

		 {

			 Head = Head->link;

			 Tell = Tell->link;

		 }

	 }

}
#include<iostream>

#include"lincklistEX.h"





int main()

{

	

	nodeType<int>* A = new nodeType<int>{ 47 };

	nodeType<int>* B = new nodeType<int>{ 500 };

	nodeType<int>* C = new nodeType<int>{ 4747 };



	linklistEX<int>* list = new linklistEX<int>;

	A->link = B;

	B->link = C;

	C->link = nullptr;



	list->insertFirst(A->info);

	list->insertLast(B->info);

	list->insertFirst(C->info);



	linklistEX<int>* list2 = new linklistEX<int>;

	list2 = list;

	list->print();

	

		system("pause");

}