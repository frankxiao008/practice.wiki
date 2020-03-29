# Part 1
### numRecords()
```c++
template <class TYPE>
int SimpleTable<TYPE>::numRecords() const{
	int rc=0;                                // 1  
	for(int i=0;records_[i]!=nullptr;i++){   // 1 + n + n
		rc++;                            // n
	}
	return rc;                               // 1
}
```
Let n represent the amount of data (number of key/value pairs) currently in the table. Let T(n) represents the number of operations needed for this function. So T(n) = 1 + 1 + n + n + n + 1 = 3n + 3.  So the time complexity is O(n). 

### Let us define that the number of opreations for numRecords() is A(n). 

```c++
	void grow(){
		Record** tmp=new Record*[capacity_+10];          // 1 + 1
		for(int i=0;i<capacity_;i++){                    // 1 + n + n
			tmp[i]=records_[i];                      // n
		}
		for(int i=capacity_;i <capacity_+10;i++){        // 1 + 10 + 10  
			tmp[i]=nullptr;                          // 10
		}
		delete[] records_;                               // 1
		records_=tmp;                                    // 1                            
		capacity_+=10;                                   // 1
	}

template <class TYPE>
void SimpleTable<TYPE>::update(const string& key, const TYPE& value){
	int idx=-1;                             //1
	int size=numRecords();                  // 1 + A(n)
	for(int i=0;i<size;i++){                // 1 + n + n
		if(records_[i]->key_ == key){   // n
			idx=i;                  // if not exits: 0, if eixts: 1 
		}
	}
	if(idx==-1){                            // 1
		if(size == capacity_){          // 1   
			grow();                 // G(n)
		}
		records_[size++]=new Record(key,value);  // 2
		for(int i=0;i<size-1;i++){               // 1 + (n-1) + (n-1) 
			for(int j=0;j<size-1-i;j++){    // 1 + 3((n-1)+(n-2)+(n-3)+... + 1) + (((n-1)+(n-2)+(n-3)+... + 1))
				if(records_[j]->key_ > records_[j+1]->key_){  // (n-1)+(n-2)+(n-3)+... + 1
					Record* tmp=records_[j];              // (1+n)/2   the average case         
					records_[j]=records_[j+1];            // 1+n       the average case    
					records_[j+1]=tmp;                    // 1+n       the average case
				}
			}
		}
	}
	else{
		records_[idx]->data_=value;                        // 1 
	} 

}

```

### update() - if the item does not exist so you need to add it as a new record and you don't need to grow the array()<br>
The total operations T(n) for update() in this scenario is T(n)= 3n + 3 + A(n) + 1 + 2 + 2n + 5/2*(n-1)n + 5n/2 + 5/2 =2.5n<sup>2</sup> + 8n + 11.5. So Time complexity of update() is O(n<sup>2</sup>)

### update() - if an item does not exist so you need to add it as a new record and you need to grow the array()<br>

Let us define the total operations for the grow function is G(n), from the above analysis, G(n)= 3n + 37
The total operations T(n) for update() in this scenario is T(n)= 3n + 3 + A(n) + 2 + G(n) + 2 + 2n + 5/2*(n-1)n + 5n/2 + 5/2 =2.5n<sup>2</sup> + 11n +  48.5. So Time complexity of update() is **O(n<sup>2</sup>)**

### update() - if the item does exist and you are just modifying what is there<br>
the total operations U(n) = 3 + 3n + A(n) + 2 = 5 + 3n + 3n + 3 = 6n + 8.
The Time complexity is O(n). 

```c++
template <class TYPE>
bool SimpleTable<TYPE>::find(const string& key, TYPE& value){
	int idx=-1;                             // 1
	for(int i=0;i<numRecords();i++){        // 1 + n*A(n) + n
		if(records_[i]->key_ == key){   // n
			idx=i;                  // 1
		}
	}
	if(idx==-1)                             // 1
		return false;                   // 1
	else{
		value=records_[idx]->data_;     // 2
		return true;                    // 1
	}
}
```

### find() - if item is there<br>
The total operation T(n) = 3 + 2n + n * A(n) + 4 = 3n<sup>2</sup> + 5n + 7 . The time complexity is O(n<sup>2</sup>)

### find() - if item is not there<br>
The total operation T(n) = 3 + 2n + n * A(n) + 2 = 3n<sup>2</sup> + 5n + 5 . The time complexity is O(n<sup>2</sup>)

### remove() function
```c++
template <class TYPE>
bool SimpleTable<TYPE>::remove(const string& key){
	int idx=-1;                            //  1
	for(int i=0;i<numRecords();i++){       //  1 + n*A(n) + n 
		if(records_[i]->key_ == key){  //  n
			idx=i;                 //  1
		}
	}
	if(idx!=-1){                           // 1
		delete records_[idx];          // 1
		int size=numRecords();         // 1 + A(n)  
		for(int i=idx;i<size-1;i++){   // 1 + n-1-idx + n-1-dix
			records_[i]=records_[i+1]; // 2(n-1-idx)
		}
		records_[size-1]=nullptr;      // 2  
		return true;                   // 1
	}
	else{
		return false;                  // 1
	}
}
```
### remove() - if item is there<br>
Let T(n) represents the number of operations needed for this function. from the above, we can know, T(n) = 3 + 2n + n*A(n) + A(n) + 4(n-idx) + 3  = 3n<sup>2</sup> + 6n + 3 + 4(n-idx) + 3   So the time complexity is O(n<sup>2</sup>). 

### remove() - if item is not there<br>
Let T(n) represents the number of operations needed for this function. from the above, we can know, T(n) = 3 + 2n + n*A(n) + 1 + 1 = 3n<sup>2</sup> + 5n + 5.  So the time complexity is O(n<sup>2</sup>). 

### isEmpty()
```c++ 
virtual bool isEmpty() const{return numRecords()==0;}  A(n) + 1
```
Let T(n) represents the number of operations needed for isEmpty() function. T(n)= A(n) + 1 = 3n + 4.
so the time complexity is also O(n). 

### copy constructor
```c++
template <class TYPE>
SimpleTable<TYPE>::SimpleTable(const SimpleTable<TYPE>& other){
	records_=new Record*[other.capacity_];     // 1
	capacity_=other.capacity_;                 // 1
	for(int i=0;i<other.numRecords();i++){     // 1 + n*A(n) + n    
	      update(other.records_[i]->key_,other.records_[i]->data_);  // n*U(n) // U(n) is the total operation of update
	}
}
```

Let T(n) represents the number of operations needed for copy constructor function. We already knows the total opreation 
for numRecords() is A(n)=. So T(n)= 1 + 1 + 1 + n*A(n) + n + n*U(n) = 3 + n*(3n + 3) + n*(2.5n<sup>2</sup> + 8n + 12) = 2.5n<sup>3</sup> + 11n<sup>2</sup> + 15n + 3. So the time complexity is O(n<sup>3</sup>).

### assignment operator
```c++
template <class TYPE>
const SimpleTable<TYPE>& SimpleTable<TYPE>::operator=(const SimpleTable<TYPE>& other){
	if(this!=&other){                             // 1
		if(records_){                         // 1 
			int sz=numRecords();          // A(n)
			for(int i=0;i<sz;i++){        // 1 + n + n
				remove(records_[0]->key_); // R(n) stands for the total operations of the the remove function 
			}
			delete [] records_;   // 1
		}
		records_=new Record*[other.capacity_];  // 2
		capacity_=other.capacity_;              // 1 
		int size=other.numRecords();            // 1 + A(n)
		for(int i=0;i<size;i++){                // 1 + 2n 
			update(other.records_[i]->key_,other.records_[i]->data_); // n*U(n),  U(n) is the total operation of update
		}

	}
	return *this;                                   // 1 
}


```
Let T(n) represents the number of operations needed for assignment operator function. We already knows the total opreation 
for numRecords() is A(n)=. So T(n)= 1 + 1 + 1 + n*A(n) + n + n*U(n) = 3 + n*(3n + 3) + n*(2.5n<sup>2</sup> + 8n + 12) = 2.5n<sup>3</sup> + 11n<sup>2</sup> + 15n + 3. So the time complexity is O(n<sup>3</sup>).


### move assignment operator
```c++
const SimpleTable<TYPE>& SimpleTable<TYPE>::operator=(SimpleTable<TYPE>&& other){
	swap(records_,other.records_);             // 3
	swap(capacity_,other.capacity_);           // 3
	return *this;                              // 1
}
```
Let T(n) represents the number of operations needed for this function. from the above, we can know, T(n) = 3 + 3 + 1.  So the time complexity is O(1). 

### move constructor
```c++
template <class TYPE>
SimpleTable<TYPE>::SimpleTable(SimpleTable<TYPE>&& other){
	capacity_=other.capacity_;             // 1
	records_=other.records_;               // 1
	other.records_=nullptr;                // 1
	other.capacity_=0;                     // 1
}
```
Let T(n) represents the number of operations needed for this function. from the above, we can know, T(n) = 1 + 1 + 1 + 1 = 4.  So the time complexity is O(1).

### destructor
```c++
template <class TYPE>
SimpleTable<TYPE>::~SimpleTable(){
	if(records_){
		int sz=numRecords();                    // 1 + A(n)
		for(int i=0;i<sz;i++){                  // 1 + n + n
			remove(records_[0]->key_);      // n*R(n)  R(n) stands for the total operations of remove()
		}
		delete [] records_;                     // 1
	}
}
```
Let T(n) represents the number of operations needed for this function. from the above, we can know, T(n) = 1 + A(n) + 1 + n + n*R(n) + 1= 3n + 3 + n + 3 + n*(3n<sup>2</sup> + 6n + 3 + 4(n-idx) + 3) = 3n<sup>3</sup> + 6n<sup>2</sup> + 4n(n-idx)+ ... 
So The time complexity for destructor is O(n<sup>3</sup>)  

# Part 2 Three improvements could be done
### 1. Add an int **nums** attribute in the SimpleTable class. and then change the numRecords() function as below:
```c++
template <class TYPE>
class SimpleTable:public Table<TYPE>{

	struct Record{
		TYPE data_;
		string key_;
		Record(const string& key, const TYPE& data){
			key_=key;
			data_=data;
		}

	};

	Record** records_;   //the table
	int capacity_; 
        int nums;       // represents the number of records in the table

}

template <class TYPE>
int SimpleTable<TYPE>::numRecords() const{
	return nums;
}
```
This can improve the efficiency of all the functions which call numRecords().

### 2. Improve the efficiency of update() function by change the following part.
```c++
records_[size++]=new Record(key,value);
for(int i=0;i<size-1;i++){
	for(int j=0;j<size-1-i;j++){
		if(records_[j]->key_ > records_[j+1]->key_){
			Record* tmp=records_[j];
			records_[j]=records_[j+1];
			records_[j+1]=tmp;
		}
	}
}
```
Change this part to the following:
```c++
records_[size++]=new Record(key,value);
Record* tmp=records_[size-1];
if(size >=2){
  for(int i=size-2; i>=0 && records_[i]->key_ > records_[i+1]->key_; i--){
		records_[i+1]=records_[i];
  }
}
arr[i+1] = tmp;
```

### 3. Improve the efficiency of copy constructor function by it to the following:
```c++
template <class TYPE>
SimpleTable<TYPE>::SimpleTable(const SimpleTable<TYPE>& other){
	records_=new Record*[other.capacity_];
	capacity_=other.capacity_;
	for(int i=0;i<other.numRecords();i++){
		update(other.records_[i]->key_,other.records_[i]->data_);
	}
}
```
```c++
template <class TYPE>
SimpleTable<TYPE>::SimpleTable(const SimpleTable<TYPE>& other){
	records_=new Record*[other.capacity_];
	capacity_=other.capacity_;
	for(int i=0;i<other.numRecords();i++){
		records_[i]=new Record(other.records_[i]->key_, other.records_[i]->data_);
	}
}
//change the assignment operator also
//replace the update function to the following code
records_[i]=new Record(other.records_[i]->key_, other.records_[i]->data_);

//destructor
template <class TYPE>
SimpleTable<TYPE>::~SimpleTable(){
	if(records_){
		int sz=numRecords();
		for(int i=0;i<sz;i++){
			delete records_[0];
		}
		delete [] records_;
	}
}
```
