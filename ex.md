# 함수

Area: JavaScript
Lesson Date: 2022년 11월 8일
Status: 완료🎉

## 목적

1. 중복되는 코드를 방지 하기 위해서
2. **모듈화** - 코드를 읽기 좋고 실행하기 편리하도록 분할

## Parameter

매개변수 - 함수 정의할 때

## Argument

전달인자 - 함수 호출할 때

- arguments 객체
    
    함수에 전달되는 인자들을 배열 형태로 나타낸 객체
    
    이 객체로 javascript에서는 매개변수를 지정하지 않고도 인자 사용가능
    
    지정하지 않은 매개변수는 undefined가 된다. 
    

## [함수는 Hoisting 된다.](https://www.notion.so/Data-Data-type-Identifier-Variable-05eb6bb92a5b45f285e39206a8ef0d66)

## Recursive call

함수가 자기 자신을 return하는 경우

무한 return할 수 있기 때문에 반드시 종료 지점을 만들어 주어야함

- 피보나치 수열
    
    ```jsx
    let last_num = 10;
    const fibo = function(n) {   
    	if(n == 1 || n == 2)    return 1   // 종료지점
    	return fibo(n-1) + fibo(n-2)
    }
    console.log(fibo(last_num));
    ```
    
- 하노이의 탑
    
    ```jsx
    let num = 5;
    let A = "A";
    let B = "B";
    let C = "C";
    var count = 0;   // 최소 이동횟수
    
    // start에서 sub를 거쳐 end까지 가는데 n개의 원반을 이동하는 이동과정 출력하는 함수
    const hanoi = (n, start, sub, end) => {
    	if(n == 1) {   // 종료지점
    		console.log(start + "에서" + end + " 로 옮긴다.");
    		count++;
    		return
    	}
    	//1단계: n-1개를 sub에 옮김
    	hanoi(n-1, start, end, sub);
                
    	//2단계: 제일 큰 1개를 end에 옮김
    	hanoi(1, start, sub, end);
    
    	//3단계: n-1개를 end로 옮김
    	hanoi(n-1, sub, start, end);
    }
    
    hanoi(num, A, B, C);
    console.log("최소 이동횟수는 " + count + "번 입니다.");
    ```
    

## Callback function

이벤트나 상태 변화가 발생하면 호출되는 함수

주로 [화살표 함수](https://www.notion.so/f3c99a4302eb45d2a9f0e3c41b1fe382)로 지정함

## Nested function

함수 안에 함수를 만드는 것

## High order function

다른 함수를 return하는 것

## Closure

함수 안에서 함수를 return해서 함수 외부에서 함수 내부의 데이터를 수정하는 것

- code
    
    ```jsx
    function outer() {
    	var x = 0;
    	return () => {
    		x++;
    		console.log(x);
    	} 
    }
    var result = outer();   // 함수를 호출해서 함수를 리턴받음
    result();   // 외부에서 함수내의 변수인 x를 수정
    result();   // 작업한 내역을 함수에 저장하면서 작업을 계속하는 것이 가능
    ```
    

## 화살표 함수

함수의 매개변수로 함수를 대입받는 형태로 많이 구현

arguments 사용 못함

callback이 아닌 경우에는 변수에 저장해서 호출해야 함
