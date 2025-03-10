C언어는 절차적 프로그래밍 언어로, 강력한 성능과 효율성을 제공하며 다양한 시스템 프로그래밍에서 사용됩니다. 아래는 C언어의 주요 문법 요소를 정리한 내용입니다.

1. 주석 (Comment) 코드에 설명을 추가할 때 사용합니다.
```c
한 줄 주석: // 뒤에 작성 여러 줄 주석: /*로 시작하고 */로 끝냄 // 이것은 한 줄 주석입니다. /* 이것은 여러 줄 주석입니다. */
```

2. 변수 선언 (Variable Declaration) 변수는 사용하기 전에 타입과 함께 선언해야 합니다. 
예시: 
```c
int a;, float b;, char c; int age; float weight; char grade;
```

3. 데이터 타입 (Data Types) C언어는 기본적인 데이터 타입을 제공합니다. 정수형: int, short, long 실수형: float, double 문자형: char 불리언: bool (헤더 파일 <stdbool.h> 필요) int num = 10; float temperature = 36.5; char letter = 'A'; 

4. 연산자 (Operators) C언어는 다양한 연산자를 제공합니다. 산술 연산자: +, -, *, /, % 비교 연산자: ==, !=, <, >, <=, >= 논리 연산자: &&, ||, ! 대입 연산자: =, +=, -=, *=, /= int a = 5, b = 3; int sum = a + b; // sum은 8 

5. 제어문 (Control Statements) 조건문: if, else if, else, switch 반복문: for, while, do-while 조건문 if (x > 0) { printf("Positive"); } else { printf("Non-positive"); } 반복문 for (int i = 0; i < 5; i++) { printf("%d\n", i); } 

6. 함수 (Functions) C언어에서 함수는 독립적으로 동작하는 코드 블록입니다. 함수는 반드시 return 타입과 함수 이름, 그리고 매개변수를 선언해야 합니다. int add(int x, int y) { return x + y; } int main() { int result = add(3, 5); // 8 printf("%d", result); return 0; } 

7. 배열 (Arrays) 배열은 동일한 데이터 타입의 값들을 저장할 수 있는 자료형입니다. int arr[5] = {1, 2, 3, 4, 5}; 

8. 포인터 (Pointers) 포인터는 다른 변수의 메모리 주소를 저장하는 변수입니다. int x = 10; int *p = &x; // p는 x의 주소를 가리킴 printf("%d", *p); // 10 출력 

9. 구조체 (Structures) 구조체는 서로 다른 타입의 데이터들을 하나의 단위로 묶을 수 있습니다. struct Person { char name[20]; int age; }; struct Person person1 = {"John", 25}; 

10. 입출력 (Input/Output) printf와 scanf는 표준 입출력 함수입니다. int num; printf("Enter a number: "); scanf("%d", &num); printf("You entered: %d", num); 

11. 헤더 파일 (Header Files) 외부 라이브러리나 함수를 사용하기 위해 포함해야 합니다. 예시: #include <stdio.h>, #include <stdlib.h> #include <stdio.h> int main() { printf("Hello, World!"); return 0; } 

12. 메모리 관리 (Memory Management) 동적 메모리 할당을 위해 malloc, calloc, realloc, free를 사용합니다. int *arr = (int *)malloc(5 * sizeof(int)); // 동적 메모리 할당 free(arr); // 메모리 해제 

이 외에도 C언어는 다양한 기능들을 제공하며, 고급 문법이나 라이브러리 사용을 통해 다양한 프로그램을 작성할 수 있습니다.

