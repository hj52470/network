# dotmatrix.c 설명

## 구조

```
응용 프로그램 ─ write / ioctl ─> frame[8] ─ 1ms마다 한 행씩 ─> 74HC595 ×2 ─> 매트릭스
```

write와 ioctl은 `frame[8]`만 바꾸고, 실제 GPIO 출력은 타이머가 담당한다.
(예외: 로드할 때와 언로드할 때의 화면 끄기)

## 설정값

| 이름 | 값 | 의미 |
| --- | --- | --- |
| `GPIO_BASE_ADDR` | 0xFE200000 | BCM2711(라즈베리파이 4) GPIO 레지스터 시작 주소 |
| `GPFSEL` | +0x00~ | 핀 기능 선택. 핀당 3비트, 001이면 출력 |
| `GPSET0` / `GPCLR0` | +0x1C / +0x28 | 비트에 1을 쓰면 해당 핀 HIGH / LOW |
| `SCAN_PERIOD_NS` | 1ms | 행 하나를 켜 두는 시간. 8행이면 초당 125화면 |
| `common_anode` | 모듈 파라미터 | 1(기본값): 1088BS/788BS, 0: 1088AS |

## 함수

| 함수 | 역할 |
| --- | --- |
| `gpio_set_output` | 핀을 출력으로 설정 |
| `gpio_write`, `gpio_pulse` | 핀 값 쓰기, 클럭 펄스 한 번 |
| `shift_byte` | 1바이트를 MSB부터 595에 밀어 넣기 |
| `matrix_output` | 극성 반영 후 행 → 열 순서로 보내고 래치 |
| `scan_callback` | 현재 행을 출력하고 다음 행으로 이동, 타이머 재등록 |
| `frame_set`, `frame_fill`, `frame_push_bar` | 화면 버퍼 갱신 |
| `scan_start`, `scan_stop` | 타이머 시작 / 정지 후 화면 끄기 |
| `dotmatrix_init`, `dotmatrix_exit` | GPIO 매핑, 장치 파일 생성 / 해제 |

## 알아둘 점

**행 바이트를 먼저 보내는 이유**
먼저 보낸 바이트가 체인 뒤쪽(U2, 행)으로 밀려나고, 나중 바이트가 U1(열)에 남는다.

**극성**
`matrix_output`의 인자는 항상 "1 = 선택/켜짐"이다. 1088AS는 행을, 1088BS는 열을 뒤집어 보낸다.

**고스팅**
행과 열을 모두 밀어 넣은 뒤 ST_CP 한 번으로 동시에 바꾸므로 이전 행의 잔상 처리가 따로 필요 없다.

**타이머 종류**
`timer_list`는 jiffy 단위라 HZ=250이면 최소 4ms, 8행에 32ms 이상이 걸려 깜빡임이 보인다. 그래서 `hrtimer`를 쓴다.

**잠금**
타이머 콜백은 인터럽트 문맥에서 돌아 mutex를 쓸 수 없다. `frame`은 spinlock으로 보호한다.

**커널 버전**
6.13부터 `hrtimer_setup`을 쓰고, 그 이전은 `hrtimer_init`을 쓰도록 분기했다.
