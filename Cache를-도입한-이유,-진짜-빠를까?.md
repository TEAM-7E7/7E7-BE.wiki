## 레디스를 도입하는 부분

1. 상세페이지
    1. 변경될 상황은 많지만 조회 요청의 횟수가 압도적으로 많을 것이라 생각해 적용
    2. 캐시 등록 : 상세페이지 조회
    3. 캐시 삭제 : 게시글 삭제, 수정, 새로운 채팅 요청, 게시글 상태 변경, 회원 탈퇴 등
2. 마이페이지 (내가 쓴 게시글, 내가 구매한 게시글)
    1. 변경의 소지가 많지 않고, 판매자의 요청과 캐시의 흐름이 일치하기에 캐싱 추적이 쉽다.
    2. 캐시 등록 : 마이페이지 조회
    3. 캐시 삭제 : 게시글 작성, 삭제, 수정, 게시글 상태 변경, 회원 탈퇴 등

상세페이지 조회요청에 대한 응답속도 테스트 (Jmeter 이용)

| Request | 캐시 | 결과 |
| :---------------------------------: | :-----------------------------: | :-----------------------------: |
| 1 | X | ![1_redis_X](https://user-images.githubusercontent.com/91590293/184055800-eb80bc30-2ddc-44c5-916c-c3c024ed5330.png) |
| 1 | O <br> uncached | ![1_redis_O_not_cashed](https://user-images.githubusercontent.com/91590293/184055795-d56bf5e4-197f-4bbd-96af-973bca8259e2.png) |
| 1 | O <br> cached | ![1_redis_O_cashed](https://user-images.githubusercontent.com/91590293/184055790-d85e5f26-c180-4f25-b9a9-00b66cfd0703.png) |
| 5 | X | ![5_redis_X](https://user-images.githubusercontent.com/91590293/184055825-d30815e8-cc98-48fc-a5f8-4a2b8041aa36.png) |
| 5 | O <br> uncached | ![5_redis_O_not_cashed](https://user-images.githubusercontent.com/91590293/184055819-69953bf6-9a10-4ef4-bd17-ba432abb0206.png) |
| 5 | O <br> cached | ![5_redis_O_cashed](https://user-images.githubusercontent.com/91590293/184055811-01e3141f-93fe-4e8e-acff-54ff371d9c34.png) |
| 10 | X | ![10_redis_X](https://user-images.githubusercontent.com/91590293/184055845-ede52709-e961-497d-8089-1add2eeeb2eb.png) |
| 10 | O <br> uncached | ![10_redis_O_not_cashed](https://user-images.githubusercontent.com/91590293/184055840-b3f1e22b-1a51-486e-843f-2cb06a98a114.png) |
| 10 | O <br> cached | ![10_redis_O_cashed](https://user-images.githubusercontent.com/91590293/184055834-c40f87c5-9a8b-4e48-a66e-72914173cc6d.png) |

1회, 5회, 10회 요청했을 때 결과에서 보다시피
- 미리 캐시 되어있을 경우가 평균, min/max 응답 속도가 가장 빠르다.
- 요청 횟수가 적을 때는 uncached된 request와 cache를 사용하지 않은 request의 결과가 비슷하지만, <br>
요청 횟수가 많아 질 수록 uncached된 request의 응답 속도가 빨라지는 결과가 나왔다.

ps. 테스트를 진행하며 스프링 프로젝트의 첫 요청이 응답이 느린 것을 확인했는데, "Servlet의 생명주기"가 그 이유였다. - [참고](https://mangkyu.tistory.com/232)

 첫 요청엔 서블릿이 초기화 되어있지 않기에 init() 메소드가 실행되고, 그 때문에 응답이 늦어졌다. <br>
이 현상 때문에 테스트의 응답 결과 중 두 개 정도의 데이터가 잘못 된 것 같아, 서블릿을 초기화 시킨 상태에서 <br> 100회 요청을 보내 다시 테스트를 진행하였다.

## 100회 결과 csv비교
![100회_테스트](https://user-images.githubusercontent.com/91590293/184056654-53878ed7-44f4-4b15-a1df-7e41d28be24d.png)

앞선 테스트 결과와 같은 결과가 나왔고, Cache를 사용하는 이유를 가장 잘 설명해주는 결과가 나온 것 같다.<br>
### 비록 캐시를 처음 등록할 때는 응답이 느려지지만, 등록한 캐시를 재사용 할수록 캐시의 효율은 높아진다.

