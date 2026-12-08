# dotmatrix_ioctl.h 설명

드라이버와 응용 프로그램이 함께 쓰는 ioctl 번호 정의.

매직 넘버는 0xC2 (fnd 0xC0, ledbar 0xC1 다음).

| 명령 | 번호 | 인자 | 동작 |
| --- | --- | --- | --- |
| `DOTMATRIX_CLEAR` | 0 | 없음 | 전부 끄기 |
| `DOTMATRIX_ALL_ON` | 1 | 없음 | 전부 켜기 |
| `DOTMATRIX_WARNING` | 2 | 없음 | 경고 아이콘 |
| `DOTMATRIX_PUSH_BAR` | 3 | 높이 0~8 (값 그대로) | 트래픽 그래프에 막대 추가 |

| 상수 | 값 |
| --- | --- |
| `DOTMATRIX_ROWS` | 8 (write 길이) |
| `DOTMATRIX_MAX_LEVEL` | 8 |

## 사용 예

```c
int fd = open("/dev/dotmatrix", O_WRONLY);
ioctl(fd, DOTMATRIX_PUSH_BAR, 5);
ioctl(fd, DOTMATRIX_WARNING);
```
