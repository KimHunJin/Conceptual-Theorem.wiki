# HashMap?
> <Key, Value>로 구성된 Map의 한 형태로 Key값은 중복을 허용하지 않고, Value값은 중복을 허용하는 자료구조.

## HashMap vs HashTable vs ConcurrentHashMap
> 기본적인 역할은 동일.

## HashTable
> Java 1.0 ~ Java 1.1에 사용.

> Synchronized가 되어있음.

## HashMap
> Java 1.2부터 생김.

> Synchronized가 되어있지 않음.

> 보통 단일 쓰레드에서 사용

> Java 1.8부터 속도가 더 빨라짐. (알고리즘 개선)

## SynchronizedMap
> Map을 Wrapping하여 HashTable처럼 동기화 시키는 방법.

> HashTable에 비해 속도가 빠름.

> 보통 멀티 쓰레드에서 사용

## ConcurrentHashMap
> Java 1.5부터 생김.

> ConcurrentUtil 안에 포함.

> HashMap + SyncronizedMap 대안

> SynchronizedMap이나 HashTable에 비해 속도가 빠르고, 쓰레드 간 동기화 보장.

> 최근에는 이게 많이 쓰임.

## 참고
[http://ooz.co.kr/71](http://ooz.co.kr/71)

[네이버D2](http://d2.naver.com/helloworld/831311)