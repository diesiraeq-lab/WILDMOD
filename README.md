## 개발자 한계와 사용자 책임

> [!WARNING]
> **개발자가 보유한 카메라는 E-M1X 한 대뿐입니다.** 실제 촬영 테스트와 성능 검증은 대부분 E-M1X로 진행하며, 앞으로도 이 기종을 기준으로 개발합니다.
>
> **v0.1.2 TEST는 E-M1X 순정 펌웨어 2.4만 지원합니다.** 이 빌드는 PC에서 변환과 저장을 확인했으며 실제 카메라에서 기동과 AF 성능을 검증하지 않았습니다.
>
> 이 프로젝트의 산출물을 사용하는 데 따른 모든 책임은 사용자 본인에게 있습니다. 제작자는 펌웨어 장입 또는 사용 중 발생하는 오작동, 기기 손상, 데이터 손실에 대해 책임을 지지 않습니다.

## 향후 개발 계획

- **지원 기종 확대 예정** — OM-D E-M1 Mark II, E-M1 Mark III, E-M5 Mark III, OM-5, OM-5 Mark II. 지원 시기는 미정입니다.
- **C-AF+TR 성능 개선** — 피사체가 갑자기 방향을 바꾸거나 잠시 가려져도 같은 대상을 계속 추적하도록 개선합니다.
- **연사 중 C-AF+TR 안정화** — 연속 촬영 중에도 프레임 사이에서 추적이 끊기지 않도록 개선합니다.
- **스팟 측광 연동** — 추적하는 피사체의 위치에 맞춰 측광 지점이 이동하도록 합니다.
- **AI 피사체 인식 연동** — 인식한 피사체의 위치를 C-AF+TR에 전달해 같은 대상을 따라가도록 합니다.

---

# WILDMOD v0.1.2 TEST

**[Windows 시험판 다운로드 · v0.1.2](https://github.com/diesiraeq-lab/WILDMOD/releases/tag/v0.1.2)**　|　[English](#english)

[![WILDMOD v0.1.2 TEST · 사막에서 촬영하는 사진가와 E-M1X 변환 화면](wildmod.png)](https://github.com/diesiraeq-lab/WILDMOD/releases/tag/v0.1.2)

릴리스의 **Assets**에서 `WILDMOD-v0.1.2-TEST.exe`를 선택하세요. 개인 검토용으로 만든 시험판이며, 포함된 E-M1X 변경 데이터의 재배포 권한은 확인되지 않았습니다.

새가 나뭇가지에서 날아오르는 순간, 추적 표시가 새를 따라가지 않고 가지에 남는다면 어디서부터 바꿔야 할까요?

WILDMOD는 Olympus와 OM SYSTEM 카메라의 연속 자동초점과 피사체 추적(C-AF+TR)을 개선하기 위한 독립 펌웨어 프로젝트입니다. 첫 번째 개발 목표는 촬영자가 지정한 피사체가 움직이기 시작할 때 추적이 바로 시작되고, 배경이 복잡해져도 같은 대상을 유지하는 것입니다.

### 지원 기종

**Olympus OM-D E-M1X · 순정 펌웨어 2.4**

Windows용 WILDMOD는 사용자가 직접 선택한 순정 BIN을 PC에서 확인하고 **AF TRACKER 0.1**을 적용한 시험용 파일을 별도로 저장합니다. 원본은 그대로 유지됩니다. 화면에 다른 기종이 표시되어도 이번 버전의 변환 지원 대상은 E-M1X뿐입니다.

- 대상 환경은 Windows 10·11과 .NET Framework 4.8입니다.
- 실행 파일은 전자서명이 없으며 제조사의 공식 제품이 아닙니다.
- 순정 펌웨어와 변환 완료 BIN은 배포하지 않습니다.

[관련 연구 · E-M1X 순정 AF 시뮬레이션 결과 보기](https://github.com/diesiraeq-lab/em1x-af-simulator)

---

## English

### Testing limitations and user responsibility

> [!WARNING]
> **The E-M1X is the only camera I own.** I use it for most field tests and performance evaluations. It will remain the reference camera for future development.
>
> **v0.1.2 TEST supports only the E-M1X with stock firmware 2.4.** Conversion and saving were tested on a PC. Camera startup and AF performance have not been tested on hardware with this build.
>
> You assume full responsibility for using any files or tools from this project. The developer accepts no liability for malfunctions, equipment damage, or data loss during firmware installation or use.

### Roadmap

- **Planned camera support** — OM-D E-M1 Mark II, E-M1 Mark III, E-M5 Mark III, OM-5, and OM-5 Mark II. No release dates have been set.
- **Improve C-AF+TR performance** when the subject changes direction or briefly disappears from view.
- **Stabilize tracking during burst shooting** so the camera can follow the same subject between frames.
- **Link spot metering to tracking** so the metering point follows the subject.
- **Integrate AI subject detection** so C-AF+TR can use the detected position to follow the same subject.

### WILDMOD v0.1.2 TEST · Windows preview

**[Download the Windows pre-release](https://github.com/diesiraeq-lab/WILDMOD/releases/tag/v0.1.2)** · Select `WILDMOD-v0.1.2-TEST.exe` under **Assets**. This build was prepared for private evaluation. Redistribution rights for the embedded E-M1X modification data have not been confirmed.

When a bird takes off, the tracking marker can stay on the branch. WILDMOD is an independent firmware project for Olympus and OM SYSTEM cameras. Its first goal is to follow a selected subject as soon as it moves and keep tracking it against a busy background.

#### Supported camera

**Olympus OM-D E-M1X · stock firmware 2.4**

WILDMOD checks a user-supplied stock BIN locally and saves a separate test file with **AF TRACKER 0.1** applied. The original stays unchanged. Only the E-M1X supports conversion in this build, even if other models appear in the interface.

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
