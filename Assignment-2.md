서울시 행정경계에 대한 shp파일과 서울시 구별 인구에 대한 속성자료를 조인해 보고자 한다.



![행정경계, 좌표계](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/7b1d96b7-25ba-4954-97bc-27601dcbf085)


먼저 서울시 행정경계에 대한 shp파일을 레이어추가하여 Open Street Map에 투영하였다. 좌표계는 사진에 나와있듯이 EPSG 5179 좌표계가 적용되어있었다.
백그라운드맵의 경계와 행정경계파일의 경계가 일치했으므로 추가적인 조정없이 다음 단계로 넘어갔다.



![행정경계 속성테이블](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/803987dc-db4d-44d7-be52-ae17ccc1b55c)

위 사진은 서울시 행정경계 파일의 속성테이블을 나타낸다. 서울시의 각 구의 이름이 하나의 열 안에 정렬되어 있는 것을 확인할 수 있었다.
이제 조인을 할 엑셀테이블을 확인해보기로 했다.


![서울시 구별인구 엑셀표](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/809514d0-4386-49e7-88db-b23e32836a25)

위 사진은 서울시 구별인구를 나타낸 엑셀파일이다. 각 구별 여성인구,남성인구,총 인구 등의 필드가 나열되어 있는 것을 확인할 수 있었다. 이제 이 엑셀파일과 서울시행정경계파일을 조인해보려고 한다. 공통된 열을 찾아 조인해야 하기 때문에 구별인구의 '자치구'열과 행정경계의 SSG_NIM열을 찾아서 조인을 실행하였다. 진행과정은 다음과 같다.

![조인 화면](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/79e4a123-1e57-4ffe-819a-48599f2ec1bb)

위와같이 조인필드와 대상필드를 설정하고 조인을 실행한다.

![조인결과](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/ed061789-f714-4f55-a0dc-68d3e25d38de)

조인결과 인구수에 관련된 정보들이 행정경계 속성테이블과 정상적으로 조인되었음을 확인할 수 있었다.


다음으로는 서울시 강남구 관광지도를 지오레퍼런싱해보기로 했다.
![강남 관광](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/9e13cb80-a738-4503-bb82-6f59d2b26663)
위 사진이 지오레퍼런싱을 해볼 관광지도이다.
지오레퍼런스를 실행시켜 10개의 포인트를 잡아보았다.

주요 사거리, 다리등의 기점등을 골라 10개정도의 포인트를 잡고 지오레퍼런스를 실행시킨 결과는 다음과 같았다.

![강남 지오레퍼결과1](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/e2fe0e21-8144-4037-bc00-0d11048439c0)

세밀하게 잘 처리되었는지 조금더 확대해서 살펴보았다.

![강남 지오레퍼결과2](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/925177f4-40ec-4b19-b3f1-c72732d99654)

적절하게 처리된 모습을 확대를 통해 확인할 수 있었다.

마지막으로 확인해본 잔여픽셀은 다음과 같았다.

![강남지오 잔여픽셀](https://github.com/KwonGyuYeop/KwonGyuYeop/assets/144092113/6974ad74-aa85-422a-8785-fea82add7a52)

