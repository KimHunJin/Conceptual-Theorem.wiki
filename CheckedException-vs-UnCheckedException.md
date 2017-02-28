# Exception
>예상할 수 있는 예외

>프로그래머가 만드는 예외

# CheckedException
> 프로그래머가 사용하는 라이브러리, 코드 등에서 new 생성자를 이용해 만들어졌고, 해당모듈을 사용하는 오브젝트에게 여기서 예외가 발생할 수 있으니 throws 키워드를 이용해 상위 caller에게 예외를 전달하든, 네가 확인해서 처리하든지 하라는 확인이 필요한 예외.

> 컴파일 타임에 해당 예외가 체크되어야 하고, 프로그래머에게 예외를 다루거나 throws exception 같은 메소드를 선언할 것을 요구

# UnCheckedExcpetion
> 프로그래머가 사용하는 라이브러리, 코드 등에서 만들어졌지만, 해당 모듈을 사용하는 오브젝트에 여기서 발생한 예외를 확인해서 처리하라는 강제를 두지 않음.

> 예외를 발생할 수 있지만 필요 없거나 어차피 네가 처리하지 못할 예외니 그냥 상위 caller로 던지라는 뜻

> 계속 던지다 보면 JVM이 받아서 프로그램을 종료하거나 처리

![Exception](https://lh3.googleusercontent.com/ULSZt5051OdQHFX8xwFfNYjwNkZ8Zszc2waDqKjae6jIinRFLc9JYngUq9oYfB7ADpb7O-bc2_lVmMrFXVEO8Fq-L1YS2_lwMZfKuol-0oyyExFbdnyCNvRDNhI6D9KpLwjvSG0)