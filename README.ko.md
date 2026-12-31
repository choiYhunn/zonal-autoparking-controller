# Zonal Autoparking Controller

[English](README.md) · 2026.07 Zonal E/E Architecture 워크숍

HPC–4개 ZCU–4개 ECU를 연결한 CAN/Ethernet 시험대에서 초음파 기반 주차 순서를 설계하고 통합했습니다. 시간 기반 조향·구동 명령과 실제 센서·구동기 동작의 차이를 디버깅했습니다.

![주차 명령의 설계 타이밍 및 4-zone 시험대 통신 경로](docs/portfolio-overview.svg)

감지 이후 1초 직진, 좌측 풀조향 2.5초 전진, 우측 풀조향 3초 후진, 후방 거리 20 cm 미만까지 후진하도록 설계했습니다. 센서 0/4000 입력, 상태 전환, 조향 부호와 Zone 3 방향 불일치를 확인했고, 제공 통신 기반에 AI 보조 Python 수정·통합을 수행했습니다.

공개 코드는 당시 실행 파일을 복제한 것이 아니라 개인 설계를 독립적으로 재구성한 모델입니다. Sensor freshness, 탐색 timeout, 시간 단조성, 정지 유지 조건은 새 모델에서 추가했습니다.

[구조](docs/architecture.md) · [FSM](docs/parking-state-machine.md) · [디버깅](docs/debugging.md) · [실물 근거](results/hardware-evidence.md) · [코드](src/parking_controller.py) · [출처 및 기여](docs/provenance.md)

```bash
python -m unittest discover -s tests -v
python -m src.demo
```

실물 기록은 프레임 수신과 후방 접근 상태 진입, timeout 후 정지 명령까지만 확인됩니다. 최종 주차 성공 및 보정 이후 재시험은 미확인입니다. Host test는 실제 CAN 통신·GPIO·구동기 안전을 검증하지 않습니다. 제공 워크숍 코드를 제외한 공개 재구성본은 MIT license입니다.
