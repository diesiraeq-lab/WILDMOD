## 개발자 한계와 사용자 책임

> [!WARNING]
> **개발자는 E-M1X와 OM-1 Mark II를 보유하고 있습니다.** 실기 테스트는 두 기종을 중심으로 진행합니다. 다른 기종은 실제 카메라에서 정상 작동하는지 확인하지 못했습니다.
>
> v0.3.1은 기존 6종의 파일 변환을 지원하는 시험판입니다. OM-1 Mark II는 최적화 중이며 이번 배포본에는 포함되지 않습니다.
>
> 이 프로젝트의 산출물을 사용하는 데 따른 모든 책임은 사용자 본인에게 있습니다. 제작자는 펌웨어 장입 또는 사용 중 발생하는 오작동, 기기 손상, 데이터 손실에 대해 책임을 지지 않습니다.
>
> OM5 실기 장입 결과 재부팅을 유발한다는 레포트가 보고되었습니다. 사용에 유의하시기 바랍니다.

## 프로젝트 성과

### 당신의 카메라가 이렇게 바뀝니다

**C-AF+TR 기능 개선** · 두 카메라의 실기 영상에서 녹색 추적 박스와 위상차 AF(PDAF) 측거점이 어떻게 표시되는지 살펴보세요.

#### OM-1 Mark II

최적화 작업 중인 개발 버전입니다. v0.3.1에서는 지원하지 않습니다.

https://github.com/user-attachments/assets/8d92cf4c-f385-4701-9058-929beb8698db

#### E-M1X

개선된 C-AF+TR의 실제 동작을 아래 영상에서 확인하세요.

https://github.com/user-attachments/assets/9597a4ed-ff7e-4d4b-8715-cbe1819f30b0

## 향후 개발 계획

- **지원 기종 확대** — OM-1 Mark II, OM-1, OM-3에 개선된 AF 추적 기능을 추가할 예정입니다.

- **C-AF+TR 성능 개선** — 피사체가 갑자기 방향을 바꾸거나 잠시 가려져도 같은 대상을 계속 추적하도록 개선합니다.
- **전자식 셔터 Low 연사** — 트래커 연동을 검토하고 연사 중 추적이 유지되는지 확인해야 합니다.
- **스팟 측광 연동** — 추적하는 피사체의 위치에 맞춰 측광 지점이 이동하도록 합니다.
- **AI 피사체 인식 연동** — 인식한 피사체의 위치를 C-AF+TR에 전달해 같은 대상을 따라가도록 합니다.

---

# WILDMOD v0.3.1

**[Windows 시험판 다운로드 · v0.3.1](https://github.com/diesiraeq-lab/WILDMOD/releases/tag/v0.3.1)**　|　[English](#english)

[![WILDMOD v0.1.4 화면 예시 · 사막에서 촬영하는 사진가와 E-M1X 변환 화면](wildmod.png)](https://github.com/diesiraeq-lab/WILDMOD/releases/tag/v0.3.1)

*위 이미지는 이전 v0.1.4 화면입니다. / Screenshot from v0.1.4.*

릴리스의 **Assets**에서 `WILDMOD-v0.3.1.exe`를 선택하세요. 개인 검토용으로 만든 시험판이며, 포함된 변경 데이터의 재배포 권한은 확인되지 않았습니다.

새가 나뭇가지에서 날아오르는 순간, 추적 표시가 새를 따라가지 않고 가지에 남는다면 어디서부터 바꿔야 할까요?

WILDMOD는 Olympus와 OM SYSTEM 카메라의 연속 자동초점과 피사체 추적(C-AF+TR)을 개선하기 위한 독립 펌웨어 프로젝트입니다. 첫 번째 개발 목표는 촬영자가 지정한 피사체가 움직이기 시작할 때 추적이 바로 시작되고, 배경이 복잡해져도 같은 대상을 유지하는 것입니다.

### v0.3.1 변경 사항

**E-M1X를 포함한 기존 6종**에 적용됩니다.

1. 전자식 셔터 사용 시 AF 추적 성능을 개선했습니다.
2. 카메라 동작 안정성을 개선했습니다.

**C-AF+TR 작동 순서**  
순정 C-AF → C-AF+TR(녹색 추적 박스) → 추가 알고리즘 작동(PDAF 측거점 표시)

> [!WARNING]
> **전원 켜기 직후** 초점을 잡으면 문제가 발생할 수 있습니다. 내부 프로세서가 부팅될 때까지 기다려 주세요.
>
> **AEL/AFL 버튼**과 현재 C-AF+TR 사이에 호환성 문제가 있습니다. 추후 수정할 예정입니다.

### PC 파일 변환 지원 기종

아래 6종과 각 기종에 표시된 순정 펌웨어 버전을 지원합니다.

| 기종 | 순정 펌웨어 |
| --- | ---: |
| E-M1X | 2.4 |
| E-M1 Mark II | 3.7 |
| E-M1 Mark III | 1.6 |
| E-M5 Mark III | 1.7 |
| OM-5 | 1.2 |
| OM-5 Mark II | 1.1 |

- 대상 환경은 Windows 10·11과 .NET Framework 4.8입니다.
- 실행 파일은 전자서명이 없으며 제조사의 공식 제품이 아닙니다.
- 순정 펌웨어와 변환 완료 BIN은 배포하지 않습니다.

[관련 연구 · E-M1X 순정 AF 시뮬레이션 결과 보기](https://github.com/diesiraeq-lab/em1x-af-simulator)

---

## English

### Testing limitations and user responsibility

> [!WARNING]
> **I own an E-M1X and an OM-1 Mark II.** I use these two cameras for field tests. I have not verified operation on other camera bodies.
>
> This pre-release supports file conversion for six models. The OM-1 Mark II is still being optimized and is not included in v0.3.1.
>
> You assume full responsibility for using any files or tools from this project. The developer accepts no liability for malfunctions, equipment damage, or data loss during firmware installation or use.
>
> It has been reported that loading OM5 onto the actual device causes a reboot. Please exercise caution when using it.

### Project results

**See how C-AF+TR changes on your camera.** Watch the green tracking box and the phase-detection AF points in the two demos.

- [OM-1 Mark II](#om-1-mark-ii) — Development preview. Optimization is underway.
- [E-M1X](#e-m1x) — On-camera tracking demo.

### Roadmap

- **Expand AF tracking support** to the OM-1 Mark II, OM-1 and OM-3.

- **Improve C-AF+TR performance** when the subject changes direction or briefly disappears from view.
- **Electronic shutter, Low burst** — Tracker integration and continuity between frames remain under review.
- **Link spot metering to tracking** so the metering point follows the subject.
- **Integrate AI subject detection** so C-AF+TR can use the detected position to follow the same subject.

### WILDMOD v0.3.1 · Windows preview

**[Download the Windows pre-release](https://github.com/diesiraeq-lab/WILDMOD/releases/tag/v0.3.1)** · Select `WILDMOD-v0.3.1.exe` under **Assets**. This build was prepared for private evaluation. Redistribution rights for the embedded modification data have not been confirmed.

When a bird takes off, the tracking marker can stay on the branch. WILDMOD is an independent firmware project for Olympus and OM SYSTEM cameras. Its first goal is to follow a selected subject as soon as it moves and keep tracking it against a busy background.

#### Changes in v0.3.1

These changes apply to the **ALL SIX supported models**.

1. Improved AF tracking with the electronic shutter.
2. Improved camera stability.

**Tracking sequence**  
Stock C-AF → C-AF+TR (green tracking box) → additional algorithm (PDAF points displayed)

> [!WARNING]
> Focusing immediately after power-on may cause problems. Allow the internal processor to finish starting up.
>
> The AEL/AFL button has a known compatibility issue with C-AF+TR. A fix is planned.

#### Supported cameras for PC file conversion

The six supported models require the stock firmware versions listed below.

| Camera | Stock firmware |
| --- | ---: |
| E-M1X | 2.4 |
| E-M1 Mark II | 3.7 |
| E-M1 Mark III | 1.6 |
| E-M5 Mark III | 1.7 |
| OM-5 | 1.2 |
| OM-5 Mark II | 1.1 |

- Target environment — Windows 10 or 11 with .NET Framework 4.8.
- This is an unsigned, unofficial build.
- Neither stock nor converted firmware files are distributed.

[Related research · E-M1X stock AF simulation results](https://github.com/diesiraeq-lab/em1x-af-simulator#english)

---

## SPECIAL THANKS

Olympus와 OM SYSTEM 카메라를 연구하는 분들을 위해 도구와 아이디어를 공유해 주신 두 분께 감사드립니다.

Thank you both for sharing tools and ideas that help others explore Olympus and OM SYSTEM cameras.

- **[flatpanda](https://github.com/flatpanda)** — [OM-EMU](https://github.com/flatpanda/om-emu) 제작자 · Creator of OM-EMU
- **[azqeurio](https://github.com/azqeurio)** — [DB FIRMWARE](https://github.com/azqeurio/om-c-firmware) 제작자 · Creator of DB FIRMWARE

---

## WILDMOD 후원 · Support WILDMOD

WILDMOD 개발을 응원하고 싶으시다면 아래 주소를 누르거나 QR 코드를 스캔해 주세요.

To support WILDMOD development, follow the link or scan the QR code below.

**[https://buymeacoffee.com/builtforwild](https://buymeacoffee.com/builtforwild)**

[![WILDMOD 후원 QR · Buy Me a Coffee](support.svg)](https://buymeacoffee.com/builtforwild)
