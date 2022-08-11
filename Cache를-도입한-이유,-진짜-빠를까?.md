
상세페이지 조회요청에 대한 응답속도 테스트 (Jmeter를 이용)

| Request 횟수 | Cache 여부 | 결과 |
| :---------------------------------: | :-----------------------------: | :-----------------------------: |
| 1 | X | ![1_redis_X](https://user-images.githubusercontent.com/91590293/184055800-eb80bc30-2ddc-44c5-916c-c3c024ed5330.png) |
| 1 | O | ![1_redis_O_not_cashed](https://user-images.githubusercontent.com/91590293/184055795-d56bf5e4-197f-4bbd-96af-973bca8259e2.png) |
| 1 | O - cached | ![1_redis_O_cashed](https://user-images.githubusercontent.com/91590293/184055790-d85e5f26-c180-4f25-b9a9-00b66cfd0703.png) |
| 5 | X | ![5_redis_X](https://user-images.githubusercontent.com/91590293/184055825-d30815e8-cc98-48fc-a5f8-4a2b8041aa36.png) |
| 5 | O | ![5_redis_O_not_cashed](https://user-images.githubusercontent.com/91590293/184055819-69953bf6-9a10-4ef4-bd17-ba432abb0206.png) |
| 5 | O - cached | ![5_redis_O_cashed](https://user-images.githubusercontent.com/91590293/184055811-01e3141f-93fe-4e8e-acff-54ff371d9c34.png) |
| 10 | X | ![10_redis_X](https://user-images.githubusercontent.com/91590293/184055845-ede52709-e961-497d-8089-1add2eeeb2eb.png) |
| 10 | O | ![10_redis_O_not_cashed](https://user-images.githubusercontent.com/91590293/184055840-b3f1e22b-1a51-486e-843f-2cb06a98a114.png) |
| 10 | O - cached  | ![10_redis_O_cashed](https://user-images.githubusercontent.com/91590293/184055834-c40f87c5-9a8b-4e48-a66e-72914173cc6d.png) |

1회 5회 10회 결과에서 보다시피 캐시가

100회 결과 csv비교
![100회_테스트](https://user-images.githubusercontent.com/91590293/184056654-53878ed7-44f4-4b15-a1df-7e41d28be24d.png)

