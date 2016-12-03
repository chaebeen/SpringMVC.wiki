- home.jsp
화면의 첫부분이다. 4개 URL 하이퍼링크를 단 메뉴를 만들었다.
SubjectController에 의해서 각각의 메뉴를 클릭시 해당하는 URL로 이동하게 된다.

- SubjectController.java
이 컨트롤러에 의해서 해당하는 URL에 대한 메소드를 실행시키게 된다.
각각의 메소드 내부에 서비스 객체를 이용하여 정보를 뷰에 전달할수 있게 된다.

- SubjectDAO.java
이 객체를 통해 DB에 있는 레코드의 정보를 가져올수 있다.

- SubjectMapper.java
DB에 있는 정보를 가져와서 이용하기 위해서는 매핑을 할 필요가 있다.
매핑을 해주는 객체가 SubjectMapper이다.

- Subject.java
수강과목 정보에 대한 모델 객체이다.

- SubjectService.java
이 서비스객체를 통해 DAO에 접근을 한다.

- DoApplication.java
서블릿으로 내년에 수강할 예상 과목을 GET방식으로 입력을 받아 이곳에서 처리를 한다.
그 정보를 받아 서비스를 거쳐 DAO에서 insert메소드를 실행시켜 DB에 데이터를 입력한다.