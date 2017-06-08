### MVC (Model View Controller)
> Model
>> 데이터를 의미.
>> 데이터를 관리/수정/수집 등을 하게 되는 부분
> View
>> UI를 그리는 곳
>> .xml, layout
> Controller
>> view와 model을 연결해 주는 역할
>> Activity, Fragment 등
안드로이드에서는 V와 C의 역할 구분이 모호하여 사용하기 애매함.
Activity에서 뷰와 컨트롤러를 모두 처리

### MVP (Model View Presenter)
> Model
>> 데이터를 의미.
>> 데이터를 관리/수정/수집 등을 하게 되는 부분
> View
>> Presenter에서 전달받은 View의 이벤트
> Presenter
>> View에서 전달된 이벤트에 대한 처리 (View와 무관한 처리만)
>> 인터페이스
프로젝트 규모가 커질수록 Presenter를 분리하기 힘들고, 문제가 발생하기 쉬움.

### MVVM (Model View ViewModel)
> Model
>> 데이터를 의미.
>> 데이터를 관리/수정/수집 등을 하게 되는 부분
> View
>> UI
> ViewModel