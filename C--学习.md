[劝学网 C++语言教程](http://www.quanxue.cn/JC_CLanguage/CppIndex.html)

## 第1章 C++与C不同点 ##

- 多态 polymorphism
- 虚拟函数 virtual function
- 函数重载 function overload
- 运算符重载 operator overload

### 书写风格 ###

C中注释只有 `/* */`

C++注释主要使用 `//`

C中没有参数的定义用void

    void myFunc(void)

C++没有参数的定义留空

	void myFunc()

### 变量和函数原型声明 ###

C中函数如果在定义之后调用可以不声明

C++中不论函数定义的先后，必须先声明

### 控制台的输入输出 ###

C中用 `stdio.h` 中的 `printf()` 和 `scanf()`

C++中用 `iostream` 中的 `cout <<` 和 `cin >>`

## 第2章 命名空间 namespace ##

### 命名空间的定义 ###

定义命名空间时用关键字 `namespace`

使用命名空间时用符号 `::`

`using` 相当于java中的 `import` 功能

嵌套时可以用别名（alias）指定命名空间

	namespace A = namespace na::nb::nc;

没有名字的命名空间的作用是：内部可以引用，而外部不能引用

## 第3章 缺省函数和函数重载 ##

- 重载 overload
- 覆盖 override

### 缺省函数 ###

可以在函数申明的时候设定缺省值

	int sum(int x=0, int y=100, int z=0);

注意：设置缺省值的参数只能是最后的几个参数。也就是说某一个参数一旦设置了缺省值，其后而的参数也必须设置缺省值。

### 函数重载 overload ###

函数的重载是指相同的函数名，只要参数数量或参数类型不一样，便进行再定义，编译之后重载的函数都具有不同的地址。虽然函数名相同实际上是不同的函数

	int add(int a, int b);
	int add(int a, int b, int c);
	double add(double a, double b);

### 重载函数的地址 ###

可以使用函数指针来取函数的地址

对于重载函数

	void space(int count);
	void space(int count, char ch);

分别定义两个函数指针

	void (*fp1)(int);
	void (*fp2)(int, char);

	fp1 = space;
	fp2 = space;

## 第4章 引用 ##

- 引用 reference

引用的用法有

1. 单独引用（独立引用）
2. 作为参数使用
3. 作为返回值使用

引用需要注意：

1. 引用在定义时必须初始化
2. 被引用的对象必须已经分配了空间，即不能为空
3. 被引用的对象不能为地址，即指针变量、数组变量不能被引用

### 函数的参数引用 ###

	void swap(int &x, int &y)

## 第5章 类 ##

- 类 class
- 实例 instance
- 对象 object
- 构造函数 constructor
- 析构函数 destructor

### 构造函数与析构函数 ###

	class CA {
	public:
		CA();
		~CA();

构造函数的重载使得实例的生成灵活而且方便

成员函数的声明和定义分开，好的编程风格是将成员函数的声明写在头文件类的定义中，而将成员函数的定义写在类的定义之外。

### 生成实例的3种方法 ###

	string strA("a"); // 直接调用构造函数

	string strB; // 先调用构造函数生成空字符串实例
	strB = string("b"); // 再调用构造函数生成吴明事理，然后复制给strB实例，无名实例立即销毁

	string *strC; // 先定义一个指针，尚未分配空间
	strC = new string("c"); // 动态调用构造函数生成实例后，再将实例地址付给指针变量
	delete strC; // 定义指针释放

## 第7章 继承 ##

- 继承 inherentance
- 基类/父类/超类 base class/parent class/super class
- 派生类 derived class
- 公有继承 public
- 私有继承 private
- 保护继承 protected

公有继承：

	class CBase;
	class CDerive : public CBase;

- 基类的私有成员：在派生类和外部都不可以访问。
- 基类的公有成员：在派生类和外部都可以访问。
- 基类的保护成员：在派生类可以访问，在外部不可以访问。

私有继承：

	class CBase;
	class CDerive : private CBase;

- 基类的私有成员：在派生类和外部都不可以访问。
- 基类的公有成员：在派生类可以访问，在外部不可以访问。
- 基类的保护成员：在派生类可以访问，在外部不可以访问。

保护继承：

	class CBase;
	class CDerive : protected CBase;

- 基类的私有成员：在派生类和外部都不可以访问。
- 基类的公有成员：在派生类可以访问，在外部不可以访问。
- 基类的保护成员：在派生类可以访问，在外部不可以访问。

## 第11章 虚函数和纯虚函数 ##

- 虚函数 virtual function
- 纯虚函数 pure virtual function

基类中的show()函数改成虚函数，在派生类中用同名函数“实装”基类的虚函数。如果派生类中没有同名函数，则仍用基类的虚函数实装。

	class CBase {
	public:
		virtual void show();
		virtual void print();
	};

	class CDerive {
	public:
		void show();
	};

	int main ()
	{
		CDerive d;
		CBase &x = d;
		CBase b;
		d.show(); // CDerive::show();
		x.show(); // CDerive::show();
		b.show(); // CBase::show();

### 纯虚函数 ###

	class CBase {
	public:
		virtual void show() = 0;
	};

	CBase b; // 错误，抽象类不能实例化

## 第12章 多态 ##

虚函数或纯虚函数自身并不实现任何功能，各个不同的类在继承时才实现不同的功能。同一个虚函数在执行时有了多种不同功能，因此称之为多态

### 链表 list ###

	class list {
	public:
		list *head;
		list *tail;
		list *next;
		int num;
		list() {head = tail = next = NULL; }
		virtual void store(int i) = 0;
		virtual int retrive() = 0;
	};

### 队列 queue ###

	class queue : public list {
	public:
		void store(int i) {
			list *item = new queue;
			if (!item) {
				cout << "fail! no allocation" << endl;
			}
			
			item->num = i;
	
			if (tail) {
				tail->next = item;
			}
			
			tail = item;
			item->next = NULL;
			
			if (!head) {
				head = tail;
			}
		}
		
		int retrive() {
			int i;
			list *p;
			
			if (!head) {
				cout << "fail! empty queue" << endl;
				return 0;
			}
			
			i = head->num;
			p = head;
			head = head->next;
			delete p;
			return i;
		}
	};

### 堆栈 ###

	class stack : public list {
	public:
	    virtual void store(int i) {
	        list *item = new stack;
	        if (!item) {
	            cout << "fail！ no allocation" << endl;
	            exit(1);
	        }
	        item->num = i;
	
	        if (head) item->next = head;
	        head = item;
	        if (!tail) tail = head;
	    }
	
	    int retrive() {
	        int i;
	        list *p;
	
	        if (!head) {
	            cout << "fail! empty stack" << endl;
	            return 0;
	        }
	
	        i = head->num;
	        p = head;
	        head = head->next;
	        delete p;
	        return i;
	    }
	};

## 第13章 实例指针 ##

### 参数与成员变量重名 ###

	class ca {
		string id;
	public:
		ca(string id) {
			this->id = id;
		}
	};

### 运算符重载 ###

	class rect {
	public:
		rect operator++() {
			// ...
		return *this;
		}
	};

	int main ()
	{
		rect r;
		rect obj;
		obj = r++;
		return 0;
	}

## 第14章 友元函数 ##

友元函数的声明，将外部访问private和protected成员的权限赋给一些函数（既可以是全局函数，也可以是其他类的成员函数），使之能够访问该类的私有和保护成员。

### 全局友元函数 ###

	class ca {
		string id;
	protected:
		string name;
	public:
		friend void fun(ca *a);
	};

	void fun(ca &a) {
		a.id = "123";
		a.name = "abc";
	}

	int main ()
	{
		ca a;
		fun(a);
	}

### 其他类的成员作为友元 ###

	class ca;
	class cb {
	public:
		void test(ca &a);
	};

	class ca {
	public:
		friend void cb::test(ca &a);
	};

	void cb:: test(ca& a) {
		a.id = "123";
		a.name = "abc";
	}

## 第16章 new和delete的使用 ##

new和delete已经完全包含C中malloc和free的功能，并且更强大、方便、安全。

### 基本数据类型的动态分配 ###

	int main()
	{
		int *i = new int;
		int *j = new int(100);

		int *iArr = new int[3];
		for (int i=0; i<3; i++) {
			iArr[i] = i;
		}

		delete i;
		delete j;
		delete []iArr;

		return 0;
	}

### 内存分配时的出错处理 ###

	int main () {
		double *arr = new double[100000];
		if (!arr) {
			return 1;
		}
		delete []arr;

		try {
			double *p = new double[100000];
			delete []p;
		} catch (bad_alloc xa) {
			return 1;
		}

		// force no exception mode
		double *ptr = new (nothrow) double[100000];
		if (!ptr) {
			return 1;
		}
		delete []ptr;

		return 0;
	}

### 用new产生类的实例 ###

	class ca {
		int x;
	public:
		ca(int x);
	};

	int main ()
	{
		ca *p = new ca(200);
		if (!p) {
			return 1;
		}
		delete p;

		return 0;
	}

## 第17章 静态类成员 ##

- 静态 static

C中用static来修饰变量，C++中还可以修饰类的成员

1. 修饰函数中的局部变量，这个变量在这个函数中，无论调用多少次都是共有的。
2. 修饰全局变量，则这个变量在当前文件中有效。在另一文件中，即使是同一程序也不再有效。
3. 修饰类的成员变量或成员函数，则这个类无论产生多少实例，这个成员都是共有的。
4. static修饰的变量的初始值为0。
5. 在类的静态成员函数中不能使用this指针，也不能作成静态虚函数。
6. 类的静态成员函数不能用const、volatile申明。

### 静态成员变量 ###

	class ca {
		static int sx;
		static string sstr;
	public:
		static int sy;
		void set(int x, string s);
		void print();
	};

	int ca::sx;
	string ca:sstr;
	ca::sy;

### 静态成员函数 ###

静态成员函数一般在公共程序中用的比较多。这样的程序与类自身关系不大，只是归类性质放在某个类中。

	class Integer {
	public:
		static int atoi(const char *s) {
			return ::atoi(s);
		}
		static int atof(const char *s) {
			return ::atof(s);
		}
	};

### 类的静态常数 ###

和静态成员变量类似功能，当不允许修改时，要定义成常数。

	class Integer {
	public:
		static const int MAX_LEN = 100;
		static const int MIN_LEN = 10;
	};

## 第18章 const和mutable ##

### const ###

在C++中，一般用const完全替代C语言的define，且功能更多。用const修饰变量，使之成为常量（或常数）。

	typedef const double CONSTANT;
	CONSTANT pi = 3.14159265;

	struct mytype {
		const int x;
		int y;
	};

### const修饰类的成员函数 ###

用const修饰类的成员函数，可以使函数内不能对任何成员变量修改。

	class ca {
		int x;
	public:
		void get(int &i, string &s) const {
			int k;
			k = 10; // allowed
			// x = k; not allowed
		}
	};

### mutable ###

用mutable修饰成员变量，可以使该成员变量即使在const成员函数中也能被修改。

	class ca{
		mutable string y;
	public:
		void get(int &i, string &s) const {
			y = "abc";
		}
	};

## 第19章 const修饰指针 ##

“const int * p1”，p1是指向int型的指针变量，然后再作为常量。变量的地址可以改变，但内容不能改变，类型也必须一致。同 “int const * p2”一样。

### const修饰某类型的指针 ###

	int main ( )
	{
	    int x = 12;
	    int y = 25;
	    char c = 'D';
	
	    const int * p1;
	
	    //新分配一块int型空间，再将p1指向新空间作为常量，OK！
	    p1 = new int(100);
	    cout << "p1: " << *p1 << endl;
	    delete p1;
	
	    //将p1指向非int型变量作为常量，NG！
	    //p1 = &c;    //类型不匹配
	
	    //将p1指向int型变量作为常量，OK！
	    p1 = &x;
	    cout << "p1: " << *p1 << endl;
	
	    //修改p1的地址，OK！
	    p1 = &y;        //地址可以被修改
	    cout << "p1: " << *p1 << endl;
	
	    //修改p1指针的值，NG！
	    //*p1 = 156;    //指针值不能被修改
	
	    //通过其它变量，间接地修改p1指针的值，OK！
	    y = 158;
	    cout << "p1: " << *p1 << endl;
	
	    return 0;
	}

### const修饰指针地址 ###

“int * const p3”，p3是指针变量，其地址作为常量并指针限制为int类型。变量的地址不可以改变，但内容可以改变。定义时必须同时赋初始值。

	int main ()
	{
		int * const p3 = &x;

		*p3 = 156;
		cout << *p3 << end;
		return 0;
	}

### const修饰指针并修饰地址 ###

“const int * const p4”，这是前2种的结合，既不允许修改地址，也不允许修改内容。