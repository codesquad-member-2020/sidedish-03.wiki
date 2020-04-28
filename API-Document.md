### API 문서

**모든  API 요청은 `ip/api` 이후의 경로를 의미합니다.**

참고: 솔라와 의견공유가 되지않은 부분이 존재해서 반환값이 달라질 수 있습니다.

#### 베스트반찬

* 전체 목록 출력:  `/best`

  <details>
  <summary>API 반환 값 보기</summary>
  <div markdown="1">

  ```json
  {
    "name": "베스트셀러",
    "description": "후기가 증명하는 베스트 반찬",
    "bestDishes": [
      {
        "categoryId": 17010200,
        "categoryName": "편리한반찬세트",
        "items": [
          {
            "id": 3,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
            "alt": "[소중한식사] 골뱅이무침 195g",
            "title": "[소중한식사] 골뱅이무침 195g",
            "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
            "normalPrice": "7,000",
            "salePrice": "6,300",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 4,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
            "alt": "[옹가솜씨] 꽁치간장조림 240g",
            "title": "[옹가솜씨] 꽁치간장조림 240g",
            "description": "생강 향이 산뜻한",
            "normalPrice": "5,800",
            "salePrice": "5,800",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          },
          {
            "id": 7,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
            "alt": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
            "title": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
            "description": "탱글탱글한 새우와 오징어를 마늘쫑과 함께 매콤하게 볶아냈어요.",
            "normalPrice": "6,900",
            "salePrice": "6,210",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 8,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
            "alt": "[빅마마의밥친구] 비빔오징어 150g",
            "title": "[빅마마의밥친구] 비빔오징어 150g",
            "description": "달콤한 신야초발효액이 포인트!",
            "normalPrice": "5,000",
            "salePrice": "5,000",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          },
          {
            "id": 17,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
            "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
            "title": "[마샐미디쉬] 유자소스 연근무침 250g",
            "description": "향긋한 유자향과 아삭한 연근",
            "normalPrice": "6,500",
            "salePrice": "6,500",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "백코특가",
                "color": "#4590f4"
              }
            ]
          },
          {
            "id": 18,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/e5646e5fc09a01a9243979b229e0572b.jpg",
            "alt": "[동네부엌] 쇠고기야채장조림 200g",
            "title": "[동네부엌] 쇠고기야채장조림 200g",
            "description": "부드러운 고기부터 밥비벼먹기 딱좋은 국물까지",
            "normalPrice": "7,400",
            "salePrice": "7,400",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 19,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/4cfd1954861ebd18b5b53e558a8e902e.jpg",
            "alt": "[소중한식사] 도라지초무침 150g",
            "title": "[소중한식사] 도라지초무침 150g",
            "description": "새콤달콤 입맛 돋우는",
            "normalPrice": "4,000",
            "salePrice": "4,000",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 20,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/422befe07f7e2860b9a83a8d7049ec2e.jpg",
            "alt": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
            "title": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
            "description": "한국식 우엉조림과는 다른 진한 감칠맛",
            "normalPrice": "3,300",
            "salePrice": "3,300",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          },
          {
            "id": 21,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/d0b5d2be962947d9534e2140d1b34b2d.jpg",
            "alt": "[빅마마의밥친구] 갈치포무침 150g",
            "title": "[빅마마의밥친구] 갈치포무침 150g",
            "description": "쉽게 접할수 없는 꼬순내가득 갈치포 무침",
            "normalPrice": "7,000",
            "salePrice": "7,000",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "백코특가",
                "color": "#4590f4"
              }
            ]
          }
        ]
      },
      {
        "categoryId": 17010330,
        "categoryName": "간편한 덮밥요리",
        "items": [
          {
            "id": 1,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2d3f99a9a35601f4e98837bc4d39b2c8.jpg",
            "alt": "[미노리키친] 규동 250g",
            "title": "[미노리키친] 규동 250g",
            "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
            "normalPrice": "7,000",
            "salePrice": "6,500",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "백코특가",
                "color": "#4590f4"
              },
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 2,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
            "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "description": "편식하는 아이도 좋아하는 건강한 연근조림",
            "normalPrice": "5,500",
            "salePrice": "5,500",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": []
          },
          {
            "id": 3,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
            "alt": "[소중한식사] 골뱅이무침 195g",
            "title": "[소중한식사] 골뱅이무침 195g",
            "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
            "normalPrice": "7,000",
            "salePrice": "6,300",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 23,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/757878b14ee5a8d5af905c154fc38f01.jpg",
            "alt": "[옹가솜씨] 달걀곤약조림 330g",
            "title": "[옹가솜씨] 달걀곤약조림 330g",
            "description": "칼로리 부담 쭉쭉 내린",
            "normalPrice": "5,800",
            "salePrice": "5,800",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          }
        ]
      },
      {
        "categoryId": 17011000,
        "categoryName": "풍성한고기반찬",
        "items": [
          {
            "id": 2,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
            "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "description": "편식하는 아이도 좋아하는 건강한 연근조림",
            "normalPrice": "5,500",
            "salePrice": "5,500",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": []
          },
          {
            "id": 18,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/e5646e5fc09a01a9243979b229e0572b.jpg",
            "alt": "[동네부엌] 쇠고기야채장조림 200g",
            "title": "[동네부엌] 쇠고기야채장조림 200g",
            "description": "부드러운 고기부터 밥비벼먹기 딱좋은 국물까지",
            "normalPrice": "7,400",
            "salePrice": "7,400",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 2,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
            "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "description": "편식하는 아이도 좋아하는 건강한 연근조림",
            "normalPrice": "5,500",
            "salePrice": "5,500",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": []
          },
          {
            "id": 8,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
            "alt": "[빅마마의밥친구] 비빔오징어 150g",
            "title": "[빅마마의밥친구] 비빔오징어 150g",
            "description": "달콤한 신야초발효액이 포인트!",
            "normalPrice": "5,000",
            "salePrice": "5,000",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          }
        ]
      },
      {
        "categoryId": 17011200,
        "categoryName": "할인특가세트상품",
        "items": [
          {
            "id": 4,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
            "alt": "[옹가솜씨] 꽁치간장조림 240g",
            "title": "[옹가솜씨] 꽁치간장조림 240g",
            "description": "생강 향이 산뜻한",
            "normalPrice": "5,800",
            "salePrice": "5,800",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          },
          {
            "id": 5,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/0221110ead70dfd455e40703bbdd6252.jpg",
            "alt": "[마더앤찬] 코다리구이 320g",
            "title": "[마더앤찬] 코다리구이 320g",
            "description": "큼지막하고 살집 많은 동태 한 마리로 만든 코다리구이입니다.",
            "normalPrice": "7,500",
            "salePrice": "6,750",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": [
              {
                "name": "백코특가",
                "color": "#4590f4"
              }
            ]
          },
          {
            "id": 17,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
            "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
            "title": "[마샐미디쉬] 유자소스 연근무침 250g",
            "description": "향긋한 유자향과 아삭한 연근",
            "normalPrice": "6,500",
            "salePrice": "6,500",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "백코특가",
                "color": "#4590f4"
              }
            ]
          },
          {
            "id": 23,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/757878b14ee5a8d5af905c154fc38f01.jpg",
            "alt": "[옹가솜씨] 달걀곤약조림 330g",
            "title": "[옹가솜씨] 달걀곤약조림 330g",
            "description": "칼로리 부담 쭉쭉 내린",
            "normalPrice": "5,800",
            "salePrice": "5,800",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 24,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/043cf496f07899e7515f761e29d1ffa9.jpg",
            "alt": "[너의반찬] 미소된장 고추무침 200g",
            "title": "[너의반찬] 미소된장 고추무침 200g",
            "description": "고소한 양념 때문에 손이 자꾸 가요",
            "normalPrice": "4,500",
            "salePrice": "4,500",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          }
        ]
      },
      {
        "categoryId": 17011400,
        "categoryName": "우리아이영양반찬",
        "items": [
          {
            "id": 2,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/7674311a02ba7c88675f3186ddaeef9e.jpg",
            "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
            "description": "편식하는 아이도 좋아하는 건강한 연근조림",
            "normalPrice": "5,500",
            "salePrice": "5,500",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": []
          },
          {
            "id": 4,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
            "alt": "[옹가솜씨] 꽁치간장조림 240g",
            "title": "[옹가솜씨] 꽁치간장조림 240g",
            "description": "생강 향이 산뜻한",
            "normalPrice": "5,800",
            "salePrice": "5,800",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          },
          {
            "id": 5,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/0221110ead70dfd455e40703bbdd6252.jpg",
            "alt": "[마더앤찬] 코다리구이 320g",
            "title": "[마더앤찬] 코다리구이 320g",
            "description": "큼지막하고 살집 많은 동태 한 마리로 만든 코다리구이입니다.",
            "normalPrice": "7,500",
            "salePrice": "6,750",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": [
              {
                "name": "백코특가",
                "color": "#4590f4"
              }
            ]
          },
          {
            "id": 10,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/c069bc32cb37727c59e1f0c2839311a0.jpg",
            "alt": "[빅마마의밥친구] 된장찌개 900g",
            "title": "[빅마마의밥친구] 된장찌개 900g",
            "description": "항아리에서 숙성시킨 집된장으로만 맛을내 짜지 않은 된장찌개",
            "normalPrice": "10,000",
            "salePrice": "10,000",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": []
          },
          {
            "id": 16,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2416b58044d49f0d3a24256f8e76163b.jpg",
            "alt": "[마더앤찬] 명란감자국  630ml",
            "title": "[마더앤찬] 명란감자국 630ml",
            "description": "간간한 저염명란과 고소한 감자가 조화로운 국이에요",
            "normalPrice": "7,000",
            "salePrice": "6,300",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": [
              {
                "name": "솔라특가",
                "color": "#f56800"
              },
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          },
          {
            "id": 17,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
            "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
            "title": "[마샐미디쉬] 유자소스 연근무침 250g",
            "description": "향긋한 유자향과 아삭한 연근",
            "normalPrice": "6,500",
            "salePrice": "6,500",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "백코특가",
                "color": "#4590f4"
              }
            ]
          },
          {
            "id": 18,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/e5646e5fc09a01a9243979b229e0572b.jpg",
            "alt": "[동네부엌] 쇠고기야채장조림 200g",
            "title": "[동네부엌] 쇠고기야채장조림 200g",
            "description": "부드러운 고기부터 밥비벼먹기 딱좋은 국물까지",
            "normalPrice": "7,400",
            "salePrice": "7,400",
            "deliveryTypes": [
              "새벽배송"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 19,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/4cfd1954861ebd18b5b53e558a8e902e.jpg",
            "alt": "[소중한식사] 도라지초무침 150g",
            "title": "[소중한식사] 도라지초무침 150g",
            "description": "새콤달콤 입맛 돋우는",
            "normalPrice": "4,000",
            "salePrice": "4,000",
            "deliveryTypes": [
              "새벽배송",
              "전국택배"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          },
          {
            "id": 20,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/422befe07f7e2860b9a83a8d7049ec2e.jpg",
            "alt": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
            "title": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
            "description": "한국식 우엉조림과는 다른 진한 감칠맛",
            "normalPrice": "3,300",
            "salePrice": "3,300",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": [
              {
                "name": "강운특가",
                "color": "#000000"
              }
            ]
          },
          {
            "id": 22,
            "mainImage": "http://public.codesquad.kr/jk/storeapp/data/f6817349118d4c671da8dca9065649a9.jpg",
            "alt": "[마더앤찬] 명란치즈계란말이 230g",
            "title": "[마더앤찬] 명란치즈계란말이 230g",
            "description": "아이반찬으로 최고 계란말이",
            "normalPrice": "4,300",
            "salePrice": "3,870",
            "deliveryTypes": [
              "전국택배"
            ],
            "badges": [
              {
                "name": "디온특가",
                "color": "#d71555"
              },
              {
                "name": "솔라특가",
                "color": "#f56800"
              }
            ]
          }
        ]
      }
    ]
  }
  ```

  </div>
  </details>

* 개별: `/best/{categoryId}`

  <details>
  <summary>API 반환 값 보기</summary>
  <div markdown="1">

  ```json
  {
    "categoryId": 17010200,
    "categoryName": "편리한반찬세트",
    "items": [
      {
        "id": 3,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
        "alt": "[소중한식사] 골뱅이무침 195g",
        "title": "[소중한식사] 골뱅이무침 195g",
        "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
        "normalPrice": "7,000",
        "salePrice": "6,300",
        "deliveryTypes": [
          "새벽배송",
          "전국택배"
        ],
        "badges": [
          {
            "name": "디온특가",
            "color": "#d71555"
          },
          {
            "name": "솔라특가",
            "color": "#f56800"
          }
        ]
      },
      {
        "id": 4,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
        "alt": "[옹가솜씨] 꽁치간장조림 240g",
        "title": "[옹가솜씨] 꽁치간장조림 240g",
        "description": "생강 향이 산뜻한",
        "normalPrice": "5,800",
        "salePrice": "5,800",
        "deliveryTypes": [
          "새벽배송",
          "전국택배"
        ],
        "badges": [
          {
            "name": "강운특가",
            "color": "#000000"
          }
        ]
      },
      {
        "id": 7,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
        "alt": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
        "title": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
        "description": "탱글탱글한 새우와 오징어를 마늘쫑과 함께 매콤하게 볶아냈어요.",
        "normalPrice": "6,900",
        "salePrice": "6,210",
        "deliveryTypes": [
          "새벽배송",
          "전국택배"
        ],
        "badges": [
          {
            "name": "솔라특가",
            "color": "#f56800"
          }
        ]
      },
      {
        "id": 8,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/bc3b777115e8377a48c7bd762fe5fdc9.jpg",
        "alt": "[빅마마의밥친구] 비빔오징어 150g",
        "title": "[빅마마의밥친구] 비빔오징어 150g",
        "description": "달콤한 신야초발효액이 포인트!",
        "normalPrice": "5,000",
        "salePrice": "5,000",
        "deliveryTypes": [
          "새벽배송"
        ],
        "badges": [
          {
            "name": "강운특가",
            "color": "#000000"
          }
        ]
      },
      {
        "id": 17,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/fdb0d5fcfb86e332505785225a6d9ade.jpg",
        "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
        "title": "[마샐미디쉬] 유자소스 연근무침 250g",
        "description": "향긋한 유자향과 아삭한 연근",
        "normalPrice": "6,500",
        "salePrice": "6,500",
        "deliveryTypes": [
          "새벽배송"
        ],
        "badges": [
          {
            "name": "백코특가",
            "color": "#4590f4"
          }
        ]
      },
      {
        "id": 18,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/e5646e5fc09a01a9243979b229e0572b.jpg",
        "alt": "[동네부엌] 쇠고기야채장조림 200g",
        "title": "[동네부엌] 쇠고기야채장조림 200g",
        "description": "부드러운 고기부터 밥비벼먹기 딱좋은 국물까지",
        "normalPrice": "7,400",
        "salePrice": "7,400",
        "deliveryTypes": [
          "새벽배송"
        ],
        "badges": [
          {
            "name": "디온특가",
            "color": "#d71555"
          },
          {
            "name": "솔라특가",
            "color": "#f56800"
          }
        ]
      },
      {
        "id": 19,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/4cfd1954861ebd18b5b53e558a8e902e.jpg",
        "alt": "[소중한식사] 도라지초무침 150g",
        "title": "[소중한식사] 도라지초무침 150g",
        "description": "새콤달콤 입맛 돋우는",
        "normalPrice": "4,000",
        "salePrice": "4,000",
        "deliveryTypes": [
          "새벽배송",
          "전국택배"
        ],
        "badges": [
          {
            "name": "디온특가",
            "color": "#d71555"
          },
          {
            "name": "솔라특가",
            "color": "#f56800"
          }
        ]
      },
      {
        "id": 20,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/422befe07f7e2860b9a83a8d7049ec2e.jpg",
        "alt": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
        "title": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
        "description": "한국식 우엉조림과는 다른 진한 감칠맛",
        "normalPrice": "3,300",
        "salePrice": "3,300",
        "deliveryTypes": [
          "전국택배"
        ],
        "badges": [
          {
            "name": "강운특가",
            "color": "#000000"
          }
        ]
      },
      {
        "id": 21,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/d0b5d2be962947d9534e2140d1b34b2d.jpg",
        "alt": "[빅마마의밥친구] 갈치포무침 150g",
        "title": "[빅마마의밥친구] 갈치포무침 150g",
        "description": "쉽게 접할수 없는 꼬순내가득 갈치포 무침",
        "normalPrice": "7,000",
        "salePrice": "7,000",
        "deliveryTypes": [
          "새벽배송"
        ],
        "badges": [
          {
            "name": "백코특가",
            "color": "#4590f4"
          }
        ]
      }
    ]
  }
  ```
  
  </div>
  </details>

#### 밥찬들(1: 든든한 반찬, 2: 국물요리, 3: 밑반찬)

* 모두 : `/foodtype`

  <details>
  <summary>API 반환 값 보기</summary>
  <div markdown="1">
  
  ```json
  [
    {
      "id": 1,
      "name": "메인 반찬",
      "description": "담기만 하면 완성되는 메인반찬",
      "dishes": [
        {
          "id": 1,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
          "alt": "[미노리키친] 규동 250g",
          "title": "[미노리키친] 규동 250g",
          "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
          "normalPrice": "7,000",
          "salePrice": "6,500",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": [
            {
              "name": "백코특가",
              "color": "#4590f4"
            },
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 2,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HDF73/0f95f44ea8e2e7930321def493753a48.jpg",
          "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
          "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
          "description": "편식하는 아이도 좋아하는 건강한 연근조림",
          "normalPrice": "5,500",
          "salePrice": "5,500",
          "deliveryTypes": [
            "전국택배"
          ],
          "badges": []
        },
        {
          "id": 3,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
          "alt": "[소중한식사] 골뱅이무침 195g",
          "title": "[소중한식사] 골뱅이무침 195g",
          "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
          "normalPrice": "7,000",
          "salePrice": "6,300",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 4,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
          "alt": "[옹가솜씨] 꽁치간장조림 240g",
          "title": "[옹가솜씨] 꽁치간장조림 240g",
          "description": "생강 향이 산뜻한",
          "normalPrice": "5,800",
          "salePrice": "5,800",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "강운특가",
              "color": "#000000"
            }
          ]
        },
        {
          "id": 5,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/0221110ead70dfd455e40703bbdd6252.jpg",
          "alt": "[마더앤찬] 코다리구이 320g",
          "title": "[마더앤찬] 코다리구이 320g",
          "description": "큼지막하고 살집 많은 동태 한 마리로 만든 코다리구이입니다.",
          "normalPrice": "7,500",
          "salePrice": "6,750",
          "deliveryTypes": [
            "전국택배"
          ],
          "badges": [
            {
              "name": "백코특가",
              "color": "#4590f4"
            }
          ]
        },
        {
          "id": 6,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/385f4106ac26f6e4fe7c640714f405a5.jpg",
          "alt": "[남도애꽃] 반건조 문어조림 120g",
          "title": "[남도애꽃] 반건조 문어조림 120g",
          "description": "씹을수록 감칠맛나는 문어살의 쫄깃함",
          "normalPrice": "4,600",
          "salePrice": "4,600",
          "deliveryTypes": [
            "전국택배"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            }
          ]
        },
        {
          "id": 7,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
          "alt": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
          "title": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
          "description": "탱글탱글한 새우와 오징어를 마늘쫑과 함께 매콤하게 볶아냈어요.",
          "normalPrice": "6,900",
          "salePrice": "6,210",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 8,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
          "alt": "[빅마마의밥친구] 비빔오징어 150g",
          "title": "[빅마마의밥친구] 비빔오징어 150g",
          "description": "달콤한 신야초발효액이 포인트!",
          "normalPrice": "5,000",
          "salePrice": "5,000",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": [
            {
              "name": "강운특가",
              "color": "#000000"
            }
          ]
        }
      ]
    },
    {
      "id": 2,
      "name": "국·찌개",
      "description": "김이 모락모락 국, 찌개",
      "dishes": [
        {
          "id": 9,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/d1fccf125f0a78113d0e06cb888f2e74.jpg",
          "alt": "[수하동] 특곰탕 850g",
          "title": "[수하동] 특곰탕 850g",
          "description": "100% 한우양지로 끓여낸 70년전통의 서울식곰탕",
          "normalPrice": "15,000",
          "salePrice": "14,200",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": [
            {
              "name": "백코특가",
              "color": "#4590f4"
            }
          ]
        },
        {
          "id": 10,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/c069bc32cb37727c59e1f0c2839311a0.jpg",
          "alt": "[빅마마의밥친구] 된장찌개 900g",
          "title": "[빅마마의밥친구] 된장찌개 900g",
          "description": "항아리에서 숙성시킨 집된장으로만 맛을내 짜지 않은 된장찌개",
          "normalPrice": "10,000",
          "salePrice": "10,000",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": []
        },
        {
          "id": 11,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/4e96f386d5a5c4459bc0ac6ffd0c1fce.jpg",
          "alt": "[탐나는밥상] 동태탕 1000g",
          "title": "[탐나는밥상] 동태탕 1000g",
          "description": "칼칼한 국물이 속 풀기에 딱 좋은 동태탕",
          "normalPrice": "14,000",
          "salePrice": "14,000",
          "deliveryTypes": [
            "전국택배"
          ],
          "badges": [
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 12,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/4e96f386d5a5c4459bc0ac6ffd0c1fce.jpg",
          "alt": "[국물닷컴] 치즈부대찌개 600g",
          "title": "[국물닷컴] 치즈부대찌개 600g",
          "description": "안주용 부대찌개와는 달라 밥말아먹기 딱 좋은",
          "normalPrice": "5,500",
          "salePrice": "4,300",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            },
            {
              "name": "강운특가",
              "color": "#000000"
            }
          ]
        },
        {
          "id": 13,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/4e96f386d5a5c4459bc0ac6ffd0c1fce.jpg",
          "alt": "[집밥의완성] 스키야키 1.5kg (2~3인분)",
          "title": "[집밥의완성] 스키야키 1.5kg (2~3인분)",
          "description": "진한 풍미의 일본식 전골, 스키야키",
          "normalPrice": "19,800",
          "salePrice": "10,000",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "백코특가",
              "color": "#4590f4"
            },
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 14,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HAA47/4e96f386d5a5c4459bc0ac6ffd0c1fce.jpg",
          "alt": "[새로미부산어묵] 프리미엄 어묵탕세트",
          "title": "[새로미부산어묵] 프리미엄 어묵탕세트",
          "description": "밀가루 0% 프리미엄 어묵에 어묵스프까지 드려요!",
          "normalPrice": "18,000",
          "salePrice": "14,400",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            }
          ]
        },
        {
          "id": 15,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/2ad963a9f63d371826748c852a0025c3.jpg",
          "alt": "[모이세] 육개장 1팩(600g)",
          "title": "[모이세] 육개장 1팩(600g)",
          "description": "제주3대해장국 맛집의 인기메뉴",
          "normalPrice": "5,900",
          "salePrice": "4,400",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 16,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/2ad963a9f63d371826748c852a0025c3.jpg",
          "alt": "[마더앤찬] 명란감자국  630ml",
          "title": "[마더앤찬] 명란감자국 630ml",
          "description": "간간한 저염명란과 고소한 감자가 조화로운 국이에요",
          "normalPrice": "7,000",
          "salePrice": "6,300",
          "deliveryTypes": [
            "전국택배"
          ],
          "badges": [
            {
              "name": "솔라특가",
              "color": "#f56800"
            },
            {
              "name": "강운특가",
              "color": "#000000"
            }
          ]
        }
      ]
    },
    {
      "id": 3,
      "name": "밑반찬",
      "description": "언제 먹어도 든든한 반찬",
      "dishes": [
        {
          "id": 17,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/H26C7/2ad963a9f63d371826748c852a0025c3.jpg",
          "alt": "[마샐미디쉬] 유자소스 연근무침 250g",
          "title": "[마샐미디쉬] 유자소스 연근무침 250g",
          "description": "향긋한 유자향과 아삭한 연근",
          "normalPrice": "6,500",
          "salePrice": "6,500",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": [
            {
              "name": "백코특가",
              "color": "#4590f4"
            }
          ]
        },
        {
          "id": 18,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/e5646e5fc09a01a9243979b229e0572b.jpg",
          "alt": "[동네부엌] 쇠고기야채장조림 200g",
          "title": "[동네부엌] 쇠고기야채장조림 200g",
          "description": "부드러운 고기부터 밥비벼먹기 딱좋은 국물까지",
          "normalPrice": "7,400",
          "salePrice": "7,400",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 19,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/4cfd1954861ebd18b5b53e558a8e902e.jpg",
          "alt": "[소중한식사] 도라지초무침 150g",
          "title": "[소중한식사] 도라지초무침 150g",
          "description": "새콤달콤 입맛 돋우는",
          "normalPrice": "4,000",
          "salePrice": "4,000",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 20,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/H602F/c8c8045696b4692107ef28c8b445ca42.jpg",
          "alt": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
          "title": "[미노리키친] 일본식 우엉조림(킨피라고보) 80g",
          "description": "한국식 우엉조림과는 다른 진한 감칠맛",
          "normalPrice": "3,300",
          "salePrice": "3,300",
          "deliveryTypes": [
            "전국택배"
          ],
          "badges": [
            {
              "name": "강운특가",
              "color": "#000000"
            }
          ]
        },
        {
          "id": 21,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/d0b5d2be962947d9534e2140d1b34b2d.jpg",
          "alt": "[빅마마의밥친구] 갈치포무침 150g",
          "title": "[빅마마의밥친구] 갈치포무침 150g",
          "description": "쉽게 접할수 없는 꼬순내가득 갈치포 무침",
          "normalPrice": "7,000",
          "salePrice": "7,000",
          "deliveryTypes": [
            "새벽배송"
          ],
          "badges": [
            {
              "name": "백코특가",
              "color": "#4590f4"
            }
          ]
        },
        {
          "id": 22,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/43c38eeffa556554c9b06301eb3e85b2.jpg",
          "alt": "[마더앤찬] 명란치즈계란말이 230g",
          "title": "[마더앤찬] 명란치즈계란말이 230g",
          "description": "아이반찬으로 최고 계란말이",
          "normalPrice": "4,300",
          "salePrice": "3,870",
          "deliveryTypes": [
            "전국택배"
          ],
          "badges": [
            {
              "name": "디온특가",
              "color": "#d71555"
            },
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 23,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/757878b14ee5a8d5af905c154fc38f01.jpg",
          "alt": "[옹가솜씨] 달걀곤약조림 330g",
          "title": "[옹가솜씨] 달걀곤약조림 330g",
          "description": "칼로리 부담 쭉쭉 내린",
          "normalPrice": "5,800",
          "salePrice": "5,800",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "솔라특가",
              "color": "#f56800"
            }
          ]
        },
        {
          "id": 24,
          "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/H0FC6/43c38eeffa556554c9b06301eb3e85b2.jpg",
          "alt": "[너의반찬] 미소된장 고추무침 200g",
          "title": "[너의반찬] 미소된장 고추무침 200g",
          "description": "고소한 양념 때문에 손이 자꾸 가요",
          "normalPrice": "4,500",
          "salePrice": "4,500",
          "deliveryTypes": [
            "새벽배송",
            "전국택배"
          ],
          "badges": [
            {
              "name": "강운특가",
              "color": "#000000"
            }
          ]
        }
      ]
    }
  ]
  ```
  
  </div>
  </details>

* 개별 : `/foodtype/{foodtypeId}`

  <details>
  <summary>API 반환 값 보기</summary>
  <div markdown="1">
  
  ```json
  {
    "id": 1,
    "name": "메인 반찬",
    "description": "담기만 하면 완성되는 메인반찬",
    "dishes": [
      {
        "id": 1,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
        "alt": "[미노리키친] 규동 250g",
        "title": "[미노리키친] 규동 250g",
        "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
        "normalPrice": "7,000",
        "salePrice": "6,500",
        "deliveryTypes": [
          "새벽배송"
        ],
        "badges": [
          {
            "name": "백코특가",
            "color": "#4590f4"
          },
          {
            "name": "디온특가",
            "color": "#d71555"
          },
          {
            "name": "솔라특가",
            "color": "#f56800"
          }
        ]
      },
      {
        "id": 2,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HDF73/0f95f44ea8e2e7930321def493753a48.jpg",
        "alt": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
        "title": "[빅마마의밥친구] 아삭 고소한 연근고기조림 250g",
        "description": "편식하는 아이도 좋아하는 건강한 연근조림",
        "normalPrice": "5,500",
        "salePrice": "5,500",
        "deliveryTypes": [
          "전국택배"
        ],
        "badges": []
      },
      {
        "id": 3,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/cad8eee316cf7151e07638aa57b32a9d.jpg",
        "alt": "[소중한식사] 골뱅이무침 195g",
        "title": "[소중한식사] 골뱅이무침 195g",
        "description": "매콤새콤달콤, 반찬으로도 안주로도 좋은",
        "normalPrice": "7,000",
        "salePrice": "6,300",
        "deliveryTypes": [
          "새벽배송",
          "전국택배"
        ],
        "badges": [
          {
            "name": "디온특가",
            "color": "#d71555"
          },
          {
            "name": "솔라특가",
            "color": "#f56800"
          }
        ]
      },
      {
        "id": 4,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/b6beada6b89af950289003d929936d9c.jpg",
        "alt": "[옹가솜씨] 꽁치간장조림 240g",
        "title": "[옹가솜씨] 꽁치간장조림 240g",
        "description": "생강 향이 산뜻한",
        "normalPrice": "5,800",
        "salePrice": "5,800",
        "deliveryTypes": [
          "새벽배송",
          "전국택배"
        ],
        "badges": [
          {
            "name": "강운특가",
            "color": "#000000"
          }
        ]
      },
      {
        "id": 5,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/0221110ead70dfd455e40703bbdd6252.jpg",
        "alt": "[마더앤찬] 코다리구이 320g",
        "title": "[마더앤찬] 코다리구이 320g",
        "description": "큼지막하고 살집 많은 동태 한 마리로 만든 코다리구이입니다.",
        "normalPrice": "7,500",
        "salePrice": "6,750",
        "deliveryTypes": [
          "전국택배"
        ],
        "badges": [
          {
            "name": "백코특가",
            "color": "#4590f4"
          }
        ]
      },
      {
        "id": 6,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/385f4106ac26f6e4fe7c640714f405a5.jpg",
        "alt": "[남도애꽃] 반건조 문어조림 120g",
        "title": "[남도애꽃] 반건조 문어조림 120g",
        "description": "씹을수록 감칠맛나는 문어살의 쫄깃함",
        "normalPrice": "4,600",
        "salePrice": "4,600",
        "deliveryTypes": [
          "전국택배"
        ],
        "badges": [
          {
            "name": "디온특가",
            "color": "#d71555"
          }
        ]
      },
      {
        "id": 7,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
        "alt": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
        "title": "[마샐미디쉬] 매콤마늘쫑 해산물볶음 180g",
        "description": "탱글탱글한 새우와 오징어를 마늘쫑과 함께 매콤하게 볶아냈어요.",
        "normalPrice": "6,900",
        "salePrice": "6,210",
        "deliveryTypes": [
          "새벽배송",
          "전국택배"
        ],
        "badges": [
          {
            "name": "솔라특가",
            "color": "#f56800"
          }
        ]
      },
      {
        "id": 8,
        "mainImage": "http://public.codesquad.kr/jk/storeapp/data/2455226945d52f5aefd51f35d663bb16.jpg",
        "alt": "[빅마마의밥친구] 비빔오징어 150g",
        "title": "[빅마마의밥친구] 비빔오징어 150g",
        "description": "달콤한 신야초발효액이 포인트!",
        "normalPrice": "5,000",
        "salePrice": "5,000",
        "deliveryTypes": [
          "새벽배송"
        ],
        "badges": [
          {
            "name": "강운특가",
            "color": "#000000"
          }
        ]
      }
    ]
  }
  ```
  
  </div>
  </details>

#### 상세페이지

* `/dish/{dishId}`

  <details>
  <summary>API 반환 값 보기</summary>
  <div markdown="1">
  
  ```json
  {
    "topImage": "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
    "description": "일본인의 소울푸드! 한국인도 좋아하는 소고기덮밥",
    "point": "70",
    "deliveryInfo": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [월 · 화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
    "deliveryFee": "2,500원 (40,000원 이상 구매 시 무료)",
    "normalPrice": "7,000",
    "salePrice": "6,500",
    "thumbImages": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4cce011a4a352c22cd399a60271b4921.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/6ef14155afc5b47e8c9efd762f7a6096.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/8744504ff3bc315f901dca1f26fe63a1.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/e30bd6de9340fc05db3cd1d1329b2c56.jpg"
    ],
    "detailSectionImages": [
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/9c2c53b40a11b79c90549a058c2da4b7.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/70b0c77d3ef5cdd6269588685bbefe43.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/72f1049b047f65f42a267d5bbd1e6204.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/768afd17faa8bf3461b8160ba0aa26bf.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/95816f09d3294641f2e0feacaa739991.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/2450219a4686d9d6d579fc04020929b4.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/4971475295545ec336c9479fabb25364.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/a8c434715709fe855f3ea1554ec362b6.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/b2b3d0d2107ab91b16e0eb804cd84bc9.jpg",
      "http://public.codesquad.kr/jk/storeapp/data/detail/HBDEF/c0dd6887c9d9368604fc70d7fc3c4598.jpg"
    ],
    "badges": [
      {
        "name": "백코특가",
        "color": "#4590f4"
      },
      {
        "name": "디온특가",
        "color": "#d71555"
      },
      {
        "name": "솔라특가",
        "color": "#f56800"
      }
    ]
  }
  ```
  
  </div>
  </details>