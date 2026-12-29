## 개발자 한계와 사용자 책임

> [!WARNING]
> **개발자가 보유한 카메라는 E-M1X 한 대뿐입니다.** 실제 촬영 테스트와 성능 검증은 대부분 E-M1X로 진행하며, 앞으로도 이 기종을 기준으로 개발합니다.
>
> 프로젝트에 포함된 다른 기종은 에뮬레이터에서 동작을 확인했습니다. **실제 카메라에서 정상적으로 작동하는지는 확인되지 않았습니다.**
>
> 이 프로젝트의 산출물을 사용하는 데 따른 모든 책임은 사용자 본인에게 있습니다. 제작자는 펌웨어 장입 또는 사용 중 발생하는 오작동, 기기 손상, 데이터 손실에 대해 책임을 지지 않습니다.

## 향후 개발 계획

- **C-AF+TR 성능 개선** — 피사체가 갑자기 방향을 바꾸거나 잠시 가려져도 같은 대상을 계속 추적하도록 개선합니다.
- **연사 중 C-AF+TR 안정화** — 연속 촬영 중에도 프레임 사이에서 추적이 끊기지 않도록 개선합니다.
- **스팟 측광 연동** — 추적하는 피사체의 위치에 맞춰 측광 지점이 이동하도록 합니다.
- **AI 피사체 인식 연동** — 인식한 피사체의 위치를 C-AF+TR에 전달해 같은 대상을 따라가도록 합니다.

---

# WILDMOD 0.1

**개발 중 · 실행 파일 미배포**　|　[English](#english)

새가 나뭇가지에서 날아오르는 순간, 추적 표시가 새를 따라가지 않고 가지에 남는다면 어디서부터 바꿔야 할까요?

WILDMOD는 Olympus와 OM SYSTEM 카메라의 연속 자동초점과 피사체 추적(C-AF+TR)을 개선하기 위한 독립 펌웨어 프로젝트입니다. 첫 번째 개발 목표는 촬영자가 지정한 피사체가 움직이기 시작할 때 추적이 바로 시작되고, 배경이 복잡해져도 같은 대상을 유지하는 것입니다.

### 0.1에서 개발하는 기능

브라우저에서 기종을 선택하고 직접 보유한 순정 펌웨어 파일을 열면, 프로그램이 기종과 버전이 맞는지 확인합니다. 변환을 지원하는 조합에서는 **AF TRACKER** 옵션을 적용하고 결과 파일을 검증할 수 있도록 개발하고 있습니다.

| 기종 | 현재 개발 범위 |
| --- | --- |
| **OM-D E-M1X** | 순정 펌웨어 2.4 기반 AF TRACKER 시험 변환 및 실기 평가 |
| OM-D E-M1 Mark II · E-M1 Mark III · E-M5 Mark III | 순정 파일 검증 및 에뮬레이터 검토. 실기 미확인 |
| OM-5 · OM-5 Mark II | 순정 파일 검증 및 에뮬레이터 검토. 실기 미확인 |

현재 이 저장소에는 소개글만 공개되어 있습니다. 실행 파일과 제조사 펌웨어는 포함되어 있지 않습니다.

[관련 연구 · E-M1X 순정 AF 시뮬레이션 결과 보기](https://github.com/diesiraeq-lab/em1x-af-simulator)

---

## English

### Testing limitations and user responsibility

> [!WARNING]
> **The E-M1X is the only camera I own.** I use it for most field tests and performance evaluations. It will remain the reference camera for future development.
>
> I have checked the other models in an emulator. **Correct operation on physical cameras has not been verified for those models.**
>
> You assume full responsibility for using any files or tools from this project. The developer accepts no liability for malfunctions, equipment damage, or data loss during firmware installation or use.

### Roadmap

- **Improve C-AF+TR performance** when the subject changes direction or briefly disappears from view.
- **Stabilize tracking during burst shooting** so the camera can follow the same subject between frames.
- **Link spot metering to tracking** so the metering point follows the subject.
- **Integrate AI subject detection** so C-AF+TR can use the detected position to follow the same subject.

### WILDMOD 0.1 · In development

When a bird takes off, the tracking marker can stay on the branch. WILDMOD is an independent firmware project for Olympus and OM SYSTEM cameras. Its first goal is to follow a selected subject as soon as it moves and keep tracking it against a busy background.

The browser tool in development checks a user-supplied firmware file against the selected camera model and firmware version. For supported combinations, it will apply the **AF TRACKER** option and verify the resulting file.

| Camera | Current scope |
| --- | --- |
| **OM-D E-M1X** | Experimental AF TRACKER conversion based on stock firmware 2.4 and testing on the camera |
| OM-D E-M1 Mark II · E-M1 Mark III · E-M5 Mark III | Stock file verification and emulator checks only |
| OM-5 · OM-5 Mark II | Stock file verification and emulator checks only |

**This repository currently contains documentation only.** No application or manufacturer firmware is available for download.

[Related research · E-M1X stock AF simulation results](https://github.com/diesiraeq-lab/em1x-af-simulator#english)

---

## SPECIAL THANKS

Olympus와 OM SYSTEM 카메라를 연구하는 분들을 위해 도구를 만들고 공유해 주신 두 분께 감사드립니다.

Thank you both for building and sharing tools that help others explore Olympus and OM SYSTEM cameras.

- **[flatpanda](https://github.com/flatpanda)** — [OM-EMU](https://github.com/flatpanda/om-emu) 제작자 · Creator of OM-EMU
- **[azqeurio](https://github.com/azqeurio)** — [DB FIRMWARE](https://github.com/azqeurio/om-c-firmware) 제작자 · Creator of DB FIRMWARE

---

## WILDMOD 후원 · Support WILDMOD

WILDMOD 개발을 응원하고 싶으시다면 아래 주소를 누르거나 QR 코드를 스캔해 주세요.

To support WILDMOD development, follow the link or scan the QR code below.

**[https://buymeacoffee.com/builtforwild](https://buymeacoffee.com/builtforwild)**

[![WILDMOD 후원 QR · Buy Me a Coffee](support.svg)](https://buymeacoffee.com/builtforwild)
