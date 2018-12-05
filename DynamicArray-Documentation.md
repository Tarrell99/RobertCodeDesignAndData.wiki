# Dynamic Array
| Robert Riley |
|----------|
| Matthew Williamson |
|s188039 |
| Code Design And Data|
## I. Requirements

### I. Descripation of Problem
- Name: Dynamic Array
- Problem Statement: Create a templated Dynamic Array
- Problem Specifcations: The Dynamic Array should multiply in size once the user inserts something beyond the current size of the array

### I. 2 Input Information
N/A
### I. 3 Output Information
displays value of chosen indx
## II. Design
### II. 1 System Architecture
- <R> * data
- usedSpace
- allocatspace
- MyDynamicArray();
-	void insterlast();

-	void removelast();

-	void sort();

-	void MakeNewArry(int basesize);

-	void returnDate(int index);
### II. 2 User interface 
 N/A
### II. 3 Object Information
- Class
+ Templated<R> Class 
- Name: DynamicArray
- Description: It is a templated class that stores values and is on run time expandable array
- Base Class: N/A
+ Class Attributes: 
+ Name: data 
- Description: The pointer is the array
Type: <R>*
- Range: any value of the specified type
  + Name allocatspace
  - Description:
- Type: int
- Range: any integer value
+ Class Operations: 
- prototype: DynamicArray() 
- Description: Default Constructor
- Pre-Conditions: 
DynamicArray created
- Post-Conditions: 
N/A
- Visibility: Public
+ prototype: void CreateArray(int initialSize) 
- Description: This sets the starting size of the array
- Pre-Conditions: 
Dynamic Array created
- Post-Conditions: 
sets size
- Visibility: Public
+ prototype: void InsertLast(R) 
- Description: inserts value last
- Pre-Conditions: 
Dynamic Array created
- Post-Conditions: 
inserts the value last in the array
- Visibility: Public
+ prototype: void DeleteLast() 
- Description: Deletes the last value in the array
- Pre-Conditions: 
Dynamic Array with values inserted
- Post-Conditions: 
Deletes the last value
- Visibility: Public
+ prototype: T getData(T) 
- Description: returnsthe value of the specified index
- Pre-Conditions: 
Dynamic Array created with values
- Post-Conditions: 
- returns the value of the index
+ Visibility: Public
  
  
  ## III. Source Code
#pragma once

#include<iostream>;



template<typename R>

class MyDynamicArray

{

public:

	MyDynamicArray();

	~MyDynamicArray();

	void insterlast();

	void removelast();

	void sort();

	void MakeNewArry(int basesize);

	void returnDate(int index);

private:

	int allocatspace;

	int usedspace;

	R* date;



};

//////////////////////////////////



template<typename R>

inline MyDynamicArray<R>::MyDynamicArray()

{

}



template<typename R>

 MyDynamicArray<R>::~MyDynamicArray()

{

}



template<typename R>

 void MyDynamicArray<R>::insterlast()

{

	if (usedspace != allocatspace)

	{

		date[usedspace] = new date;

		usedspace++;

	}

	else

	{

		R* temp = new R[allocatspace * 2];

		for(int i )for (int i = 0; i < usedElements; i++)

		{

			temp[i] = data[i];

			delete data;

		}

		for (int i = 0; i < usedElements; i++)

		{

			data[i] = temp[i];

			delete temp;

		}

		data[usedElements] = newdata;

		usedElements += 1;

		

	}

}



template<typename R>

 void MyDynamicArray<R>::removelast()

{

	usedspace -= 1;

}



template<typename R>

inline void MyDynamicArray<R>::sort()

{

	for (int i = 0; i < usedspace; i++)

	{

		for (int j = 1; j < usedspace; j++)

		{

			if (i > j)

			{

				int temp = i;

				i = j;

				j = temp;

			}

			else

			{

				j++;

				i++;

			}

		}

	}

}



template<typename Robert>

 void MyDynamicArray<Robert>::MakeNewArry(int basesize)

{ 

	date = new array[basesize]

	allocatspace = basesize;

	usedspace = 0

}



template<typename R>

 void MyDynamicArray<R>::returnDate(int index)

{

	 if (index = usedspace)

	 {

		 return date;

	 }

  

}