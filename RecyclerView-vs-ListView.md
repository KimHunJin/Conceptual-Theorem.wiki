# RecyclerView
Android 5.0 preview가 나오면서 Support-Library-v7에 정식으로 추가.

ListView 보다 높은 확장성과 유연성을 가지고 있음.

### LayoutManager
RecyclerView를 생성시 반드시 생성해야 함.

모든 아이템 뷰의 레이아웃을 관리.

수평/수직/그리드 형태의 다양한 배치 가능.

### ViewHolder
ListView에서는 패턴으로 사용되었지만, RecyclerView에서는 필수적으로 사용해야 함.

### Adapter
ListView와 동일한 구조.

해당 아이템의 데이터와 뷰 간의 처리를 담당.

### ItemDecoration
ListView의 Divider 대신 RecyclerView에서는 ItemDecoration을 사용한다.

Offset을 추가하거나 아이템을 꾸미는 작업을 할 수 있다.

### HeaderView, FooterView
ListView에서 제공하던 HeaderView와 FooterView를 더이상 제공하지 않음.

재활용 되지 않는 문제점을 해결.

Adapter에서 ViewType를 통해 Header와 Footer를 제어할 수 있음.

#출처
*** http://www.kmshack.kr/2014/12/%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C-listview%EC%97%90%EC%84%9C-recyclerview%EB%A1%9C-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%ED%95%98%EA%B8%B0/

*** http://www.kmshack.kr/2014/10/android-recyclerview/