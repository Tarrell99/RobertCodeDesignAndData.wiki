# Bubble Sort
| Robert Riley |
|----------|
| Matthew Williamson |
|s188039 |
| Code Design And Data|
## I. Requirements

### I. Descripation of Problem
** Name: Bubble Sort
-**Problem Statement: Make some sort of sorting algorithim to compare custom data types
-** Problem Specifcations: It has to sort through a custom data type and put them in a specifc order.

### I. 2 Input Information
N/A
### I. 3 Output Information
N/A
## II. Design
### II. 1 System Architecture
Struct Dragon
int main()
### II. 2 User interface
N/A
### II. 3 Object Information
  - Struct
     ** Name: Dragon
** Descripation: custom type for sorting

** Class Attributes: **

  ** Name: m_Health

   ** Descripation: the HP of the Dragon

   ** Type: integer

   ** Range: any number
  
** Class Operations: 
  ** protype: bool operator > (const Player&)
  
  ** Descripation:greater than overload
  
  ** Pre-Conditions: Dragons are made
  
  ** Post-Conditions: looks at all the dragons made and compares them
  
  ** protype: void Dragon::Dragons(Dragon arr[], int size)
  
  ** Descripation: sortd the dragons by largest to smallest accoding to heath
  
  ** Pre-Conditions: Dragons are made
  
  ** Post-Conditions: compares dragons
  
  **Visibility:**
  ## III. Source Code
#include<iostream>



struct Dragon

{

	bool operator <(const Dragon& other);

	int heath;

	 void Dragons(Dragon arr[], int size);

};



bool Dragon::operator<(const Dragon& other)

{

	return this->heath < other.heath;

}



void Dragon::Dragons(Dragon arr[], int size)

{

	 Dragon temp;

	for (int i = 0; i < size; i++)

	{

		for (int j = 0 ; j < size; j++)

		{

			

			if (arr[i] < arr[j])

			{

				temp = arr[i];

				arr[i] = arr[j];

				arr[j] = temp;

				

			}

		}

	}

}



int main()

{

	// call the function on an arry where the arry has the Hps of the playes and it sourts them in 

	// desending order and return the player with the lest Hp.

	Dragon dragon1;

	Dragon dragon2;

	Dragon dragon3;

	dragon1.heath = 20;

	dragon2.heath = 900;

	dragon3.heath = 47;



	Dragon arr[3] = { dragon1, dragon2, dragon3 };



	Dragon test;



	test.Dragons(arr, 3);



	system("pause");

}