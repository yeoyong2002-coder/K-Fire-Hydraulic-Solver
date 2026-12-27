<img width="1102" height="602" alt="a" src="https://github.com/user-attachments/assets/c85c54b2-e9fa-4c06-a1c1-c1b9064d6383" />
# K-Fire Hydraulic Solver

**스프링클러 설비 수리계산 프로그램 | Sprinkler System Hydraulic Calculation Software**

[![Download](https://img.shields.io/badge/Download-v8.1.0-blue?style=for-the-badge)](https://github.com/yeoyong2002-coder/K-Fire-Hydraulic-Solver/releases/latest)
[![사용법 강좌](https://img.shields.io/badge/홈페이지-사용법_강좌-red?style=for-the-badge)](https://kfsl.kr/tutorial/)
[![Blog](https://img.shields.io/badge/Blog-소개글-orange?style=for-the-badge)](https://firesafety.tistory.com/180)

---

## 다운로드 | Download

**[최신 버전 다운로드 (v8.1.0)](https://github.com/yeoyong2002-coder/K-Fire-Hydraulic-Solver/releases/latest)**

## 사용자 매뉴얼 | User Manual

프로그램 사용 방법은 홈페이지 강좌를 참고하세요.

- [K-Fire Hydraulic Solver 사용법 강좌](https://kfsl.kr/tutorial/)

## 기술문서 | Technical Reference

설치 파일과 함께 공개하는 기술문서 PDF입니다. 새 버전이 배포되어도 이 폴더의 파일은 유지·갱신됩니다.

| 문서 | 한국어 | English |
|------|--------|---------|
| 수리계산 | [PDF](docs/K-Fire_Hydraulic_Engineering_Overview_ko.pdf) | [PDF](docs/K-Fire_Hydraulic_Engineering_Overview_en.pdf) |
| 물도달시간 (WDT) | [PDF](docs/K-Fire_WDT_Engineering_Overview_ko.pdf) | [PDF](docs/K-Fire_WDT_Engineering_Overview_en.pdf) |
| 검증보고서 | [PDF](docs/K-Fire_Verification_Report_ko.pdf) | [PDF](docs/K-Fire_Verification_Report_en.pdf) |

> 출력물 워터마크를 제외하면 **기능 제한 없이 무료**로 전체 기능을 사용할 수 있습니다.
>
> Free to use with full features (watermark on reports only for unregistered version).

---

## 소개 | About

배포판 출시 후 많은 업그레이드를 거쳐 정식 버전을 배포하게 되었습니다.
**V2.4.2 이전 버전에서 만든 파일은 호환되지 않거나 부속류 및 밸브 DB를 갱신해야 합니다.**

After numerous upgrades since the initial release, the official version is now available.
Files created in versions prior to V2.4.2 may not be compatible, or the fittings/valve DB must be updated.

---

## 다국어 지원 | Multilingual Support

한국어 · English · 日本語 · Español · 中文 · Tiếng Việt

---

## 버전별 주요 업그레이드 내역 | Version History

### V8.1.0 (최신 | Latest)

- 계산 결과보기 그래픽 화면에서 배관·밸브·펌프·수조를 바로 수정하고 재계산할 수 있도록 개선
- DB 규칙 변경: 기본 배관 3종(KSD3507·KSD3562·NFPA STD#40), NFPA 표의 부속 등가길이, 기본 스프링클러헤드, NFSC K80 배관구경 기준은 프로그램 기본값으로 고정하고, 나머지는 유저가 추가·수정·삭제할 수 있음 (DB 초기화 메뉴는 없앴으며, 프로그램 기본값에 해당하는 DB를 수정하여 사용했다면 수정 전 값으로 돌아감)
- 오리피스 손실계수를 최대 10,000으로 제한하던 것을 해제 (배관구경의 약 1/8보다 작은 오리피스가 있는 기존 도면은 압력강하가 커지고 유량이 줄어들 수 있음)
- 버그 수정 및 사용자 편의성 개선
- Pipes, valves, pumps and tanks can now be edited directly in the graphical results view and recalculated right away
- Library rules changed: the 3 default pipe standards (KSD3507, KSD3562, NFPA STD#40), the fitting equivalent lengths in the NFPA table, the default sprinklers and the NFSC K80 pipe sizing rule are now fixed to the program defaults; everything else can be added, edited or deleted (the library reset menu has been removed, and if you had edited any of the fixed default data, it returns to its original values)
- Removed the 10,000 upper limit on the orifice loss coefficient (in existing drawings with orifices smaller than about 1/8 of the pipe diameter, the pressure drop may increase and the flow may decrease)
- Bug fixes and improved usability

### V8.0.0

- 계산결과를 직관적이고 더 쉽게 이해하도록 그래픽 디자인 방식으로 개선
- 설계용량이 다른 각각의 구역을 모두 만족하는 펌프 선정 기능 (NFPA N185양식 작성법)
- 배관과 부속류 최대 구경을 DN600까지 확대함
- 펌프 흡입압력이 -0.5 bar보다 낮으면 계산을 멈추고 안내
- 버그 수정 및 사용자 편의성 개선 (최근 도면 열기, 미니맵 옮기기 등)
- 이 버전에서 저장한 도면은 v7.8.1 이하에서 열리지 않습니다
- Calculation results are now shown graphically, making them more intuitive and easier to understand
- Added pump selection that satisfies every zone when each has a different design demand (plotted on the NFPA N^1.85 graph format)
- Extended the maximum size of pipes and fittings to DN600
- If the pump suction pressure is below -0.5 bar, the calculation stops and explains why
- Bug fixes and improved usability (recent drawings, movable minimap, etc.)
- Drawings saved in this version cannot be opened in v7.8.1 or earlier

### V7.8.1

- 설치파일과 프로그램에 회사 디지털 서명 적용 (설치할 때 게시자 이름으로 회사명 표시)
- 기능과 계산 결과는 v7.8.0과 동일
- Added the company's digital signature to the installer and program (the company name is now shown as the publisher during installation)
- Features and calculation results are the same as v7.8.0

### V7.8.0

- 계산 결과 및 보고서 요약이 쉽게 이해되도록 내용과 디자인 개선
- 산출내역서 자동 출력 기능 추가 (도면의 물량과 노무비를 엑셀로 저장)
- 배관구경 자동설정 정밀도 개선
- 배관 유속 색의 기준값 표시 및 유저 설정 기능 추가
- 감압밸브 설치 시 특정 조건에서의 계산 오류 수정
- 부동액 계산의 점도 적용 오류를 수정하여 압력 계산 정확도 개선
- 버그 수정 및 사용자 편의성 개선
- Improved the content and design of calculation results and report summaries for easier understanding
- Added automatic Quantity & Labor Estimate output (saves drawing quantities and labor to Excel)
- Improved the precision of automatic pipe sizing
- Added a display of the velocity limits for pipe colors, with user-defined settings
- Fixed a calculation error under certain conditions when a pressure reducing valve is installed
- Fixed how viscosity is applied in antifreeze calculations, improving pressure accuracy
- Bug fixes and improved usability

### V7.7.2

- 여러 대의 펌프 중 밸브가 잠긴 펌프가 있는 경우 설계용량 계산에서 유량과 압력이 잘못 계산될 수 있던 오류 수정
- 승압 펌프 곡선의 운전점 표시 개선
- 물도달시간 계산에서 한계 유속 이하에서 예상 이송시간 개선
- 펌프 라이브러리 저장·덮어쓰기 편의성 개선
- 버그 수정 및 사용자 편의성 개선
- Fixed an error where flow and pressure could be miscalculated in the design demand calculation when one of several pumps has a closed valve
- Improved the operating point display on booster pump curves
- Improved the estimated transit time below the critical velocity in water delivery time calculations
- Easier saving and overwriting in the pump library
- Bug fixes and improved usability

### V7.7.1

- 배관 회전과 각도 구현을 간단하게 할 수 있도록 기능 개선
- Rotating pipes and setting their angles is now simpler

### V7.7.0

- 트리·그리드·원형 배관을 쉽고 간단하게 그릴 수 있도록 기능 개선
- Tree, grid and circular piping can now be drawn more easily and simply

### V7.6.0

- 펌프 커브 입력 방법 개선
- 화면 내 다양한 정보 툴팁 추가
- 화면 디자인 개선
- 버그 수정 및 사용자 편의성 개선
- Improved pump curve input
- More on-screen information in tooltips
- Improved screen design
- Bug fixes and usability improvements

### V7.5.1

- 계산 수렴 성능 최적화
- 펌프 커브 편집 편의성 개선
- 화면창 일부 디자인 개선
- Optimized solver convergence
- Easier pump curve editing
- Design improvements to some windows

### V7.5.0

- 펌프·수조·밸브 등 활성/비활성/잠금 기능 최적화
- 배관 연속그리기 기능 개선
- 프로그램 구조 최적화
- 사용자 편의성 개선
- Optimized Active/Inactive/Lock for pumps, tanks, valves and other devices
- Improved continuous pipe drawing
- Optimized program structure
- Usability improvements

### V7.4.0

- 배관그리기 기능 혁신 - 마우스로 연속으로 그리기
- 기타 사용자 편의성 개선
- Major upgrade to pipe drawing - draw pipes continuously with the mouse
- Other usability improvements

### V7.3.0

- 아이콘으로 헤드·밸브 등 쉽게 배관에 그리기
- 기타 편의사항 개선
- Easily place heads, valves and more onto pipes with icons
- Other usability improvements

### V7.2.0

- 싱글인터락 물도달 계산 결과 동영상 개선
- 다양한 화면배율 대응 가능한 프로그램 화면최적화
- 프로그램 최적화 및 편의사항 개선
- Improved single-interlock water delivery result video
- Optimized program display for various screen scaling settings
- Program optimization and usability improvements

### V7.1.2

- 헤드와 노즐 각각 설계압력 지정이 가능
- 노즐 DB 압력·유량 입력 시 K값 자동 반영방식으로 변경
- 사용방법 개선 등
- Individual design pressure can now be set for each head and nozzle
- Nozzle DB now auto-calculates K-factor from pressure and flow inputs
- Usability improvements and bug fixes

### V6.9.1

- 창고 스프링클러 전용 툴 추가
- 3D뷰어와 2D 연동 기능 강화
- 자잘한 버그 수정 및 사용자 편의성 확대
- Dedicated storage sprinkler tool added
- Enhanced 3D viewer and 2D drawing linkage
- Minor bug fixes and improved usability

### V6.8.0

- 마우스 근접시 배관과 노드 자동 선택 표시
- 작업처리속도 향상
- 휴식시간 알림
- 자잘한 버그 수정 및 사용자 편의성 확대
- Pipes and nodes are automatically highlighted for selection when the mouse is near
- Faster work processing speed
- Break time reminder
- Minor bug fixes and improved usability

### V6.6.0

- 대규모 배관 작업 시 편의를 위한 노드 크기 조절 기능
- 대규모 배관 작업 시 도면의 확대·축소·이동 속도 2~4배 향상
- 자잘한 버그 수정 및 사용자 편의성 확대
- Adjustable node size for easier work on large piping networks
- Zooming and panning 2–4× faster on large piping networks
- Minor bug fixes and improved usability

### V6.5.0

- 릴리프밸브 및 정유량밸브 추가
- 자주 쓰는 배관 모양을 저장해 두고 어느 도면에서든 붙이기(기본 블럭 9개 포함)
- 배관 자유 각도 및 회전 구현
- 2D에서 그리는 대로 3D 보기에 (실시간) 반영
- 사용자 편의 기능 대폭 개선 및 자잘한 버그 수정
- Relief valve and constant flow valve added
- Save frequently used pipe layouts and paste them into any drawing (9 default blocks included)
- Pipes at any angle, with rotation
- Drawing in 2D is reflected in the 3D view (in real time)
- Major usability improvements and minor bug fixes

### V5.5.8

- 배관 우클릭으로 흐름 방향 뒤집기
- 헤드 다중선택 시 규격과 상태를 따로 변경
- 싱글인터록 물도달시간: 충수 중 헤드개방을 기본으로 끔
- 부동액 수리계산: 실행할 때마다 경계노드를 다시 지정
- 평평한 펌프 곡선이 계산을 막던 문제 수정

### V5.5

- 건식설비 물도달시간 (계산, 그래프, 2D 재생, 3D 시네마, mp4)
- 부동액 수리계산
- 배관 구경 자동 산정
- 45° 엘보 그리기

### V3.4

- 다중 배관 선택 후 배관 종류, 구경, C, 거칠기를 각각 독립적으로 변경 가능
- 배관 라이브러리 기능 향상 및 일부 버그 수정
- Multiple pipe selection: independently change pipe type, diameter, C-factor, roughness
- Pipe library enhancements and bug fixes

### V3.1

- 등가길이 계산 방식 변경: L/D 방식 → NFPA13 표준 등가길이
- NFPA13 호스스트림 기능 반영
- Changed equivalent length calculation from L/D method to NFPA13 standard
- NFPA13 hose stream function added

### V2.4.2

- 등가길이 환산계수 조도C 반영 및 구경D 미반영 부분 수정
- 정품 등록 시 HWID 키 추출 방식 개선

### V2.4.1

- 노즐 추가 시 색상 자동 반영
- 사소한 버그 수정

### V2.4.0

- 배관 중간 노드 삭제 기능
- 다양한 도구 추가: 스프링클러 작동시간, NFPA13 살수밀도, 노즐 방수량, 연기발생량 계산 등
- Various tools: sprinkler operation time, NFPA13 discharge density, nozzle flow, smoke generation

### V2.3

- 배관 생성 시 화살표 클릭으로 간단 생성
- 배관 분할 시 마우스로 분할 위치 설정
- 배관·노드 속성 Ctrl-C/V 복사·붙여넣기 단축키
- 배관 및 노드 다중 선택 후 일괄 수정·삭제
- 체크밸브 사용 기능 추가
- 다크모드 지원
- 보고서 출력 형식 및 내용 전면 개편
- 유량분포 그래프 보기 기능

---

## 정품 등록 | License

| 구분 | 내용 |
|------|------|
| 무료 버전 | 전체 기능 사용 가능, 보고서에 워터마크 표시 |
| 정품 등록 | 보고서 워터마크 제거 |
| 가격 | **90만원 / 년** |
| 무료 체험 | **2개월 무료 정품 등록 제공** |

2개월 무료 정품 등록: 프로그램 상단 메뉴 **도움말 → 정품등록** 클릭 후 '내 HWID'를 복사하여 아래로 문의해 주세요.

---

## 문의 | Contact

- ✉️ yeoyong2002@hanmail.net
- 📝 [블로그 소개글 | Blog](https://firesafety.tistory.com/180)
