# Meterline 개인정보 처리 안내 / Privacy Notice

> **개정일 2026-12-02** · 운영자 HwanBong Baek · 문의와 최신판은 Meterline을 내려받은 배포 페이지에서 안내합니다

---

## 한국어

### 요약
Meterline은 Mac의 네트워크 속도, CPU, 메모리를 메뉴 막대에 보여주는 앱입니다. 계정이 없고, 분석·추적·광고·크래시 리포트 도구를 쓰지 않습니다. 기본 설정에서 인터넷으로 보내는 것은 **없습니다.** 인터넷으로 무언가를 보내는 기능은 두 가지뿐이며, 둘 다 사용자가 직접 켜야 동작합니다. 기본으로 켜져 있는 게이트웨이 핑은 기본 게이트웨이(보통 집이나 사무실의 공유기)로만 보냅니다.

### 1. 수집하지 않는 것
- 이름, 이메일, 계정, 기기 식별자 같은 개인 식별 정보
- 사용 통계, 분석 데이터, 광고 식별자, 크래시 리포트
- 위치 좌표
- 방문한 웹사이트, 통신 내용(패킷). Meterline은 네트워크 인터페이스를 지나간 **바이트 수만** 셉니다.

### 2. 이 Mac에만 저장하는 것
| 항목 | 내용 | 저장 위치 |
|---|---|---|
| 설정 | 단위, 표시 형식, 메뉴 막대 항목, 알림 조건, 핑 설정, 공인 IP 조회 동의 여부 등 | `~/Library/Preferences/com.meterlineapp.meterline.plist` |
| 사용량 기록 | 시간(1시간) 단위로 인터페이스별 다운로드·업로드 바이트 수와 앱이 측정한 시간. **400일** 보관 후 자동 삭제, 최대 30 MB | `~/Library/Application Support/com.meterlineapp.meterline/` (기록 데이터베이스와 앱이 만든 백업 사본) |

- 위 데이터는 외부로 보내지 않습니다.
- 다음은 **저장하지 않습니다**: Wi-Fi 이름(SSID), 위치, 공인 IP 주소, 실행 중인 앱·프로세스 목록, 핑 결과. 이 값들은 화면에 보이는 동안 메모리에만 있습니다.
- macOS 시스템 로그에는 오류 번호, 상태 코드, 바이트 수 같은 숫자 정보만 남깁니다. Wi-Fi 이름, 공인 IP, 핑 대상 주소, 응답 시간, 프로세스 이름은 남기지 않습니다.

**이전 개발 빌드에서 옮겨 오는 경우**
이 Mac에서 이전 개발 빌드(NetPulse, `com.personal.netpulse`)를 쓴 적이 있으면, Meterline을 처음 실행할 때 그 설정과 사용량 기록을 가져올지 **한 번 묻습니다.** 동의할 때만 이 Mac 안에서 복사하며, 원본은 지우거나 바꾸지 않습니다. 이때 **외부 전송과 관련된 설정(공인 IP 조회 켬과 동의 기록, 인터넷 핑 켬과 대상)은 가져오지 않습니다.** 가져온 뒤에도 두 기능은 꺼져 있고, 다시 쓰려면 직접 켜고 동의해야 합니다.

### 3. 기기 밖으로 보내는 것
| 기능 | 기본값 | 언제, 얼마나 자주 | 보내는 내용 | 상대방이 알 수 있는 것 |
|---|---|---|---|---|
| **인터넷 핑** (인터넷 지연 시간) | **꺼짐.** 첫 실행 안내나 설정에서 켭니다 | 켠 경우, **팝오버가 열려 있는 동안에만 2초마다** 1회. 팝오버가 닫혀 있으면 보내지 않습니다 | 설정한 대상(기본 **1.1.1.1**, Cloudflare)으로 고정 내용의 ICMP 에코 요청(약 32바이트). ICMP를 쓸 수 없으면 대상의 TCP 443에 연결했다가 데이터 없이 바로 닫습니다 | 이 Mac의 공인 IP 주소와 요청 시각 |
| **공인 IP 조회** | **꺼짐.** 켤 때 안내를 보여주고 동의를 받습니다 | 켠 경우: 켜는 순간, 네트워크가 바뀐 뒤(5초 후), 팝오버를 열었는데 마지막 조회가 30분보다 오래됐을 때. 자동 조회는 **5분에 최대 1회**, "새로 고침"은 10초에 최대 1회. 실패하면 1·2·4·8·16·30분 뒤, 그 뒤로 30분 간격으로 다시 시도합니다 | `https://api.ipify.org`와 `https://api64.ipify.org`로 HTTPS 요청. 요청 헤더는 `User-Agent: Meterline/<앱 버전>`(예: `Meterline/1.0.0`)과 `Accept: text/plain` 두 개뿐이고, 쿠키·계정·기기 식별자는 보내지 않습니다 | 이 Mac의 공인 IP 주소, 요청 시각, Meterline 앱 버전. ipify 운영자는 방문자 정보를 기록하지 않는다고 밝히고 있지만 정식 이용약관은 없습니다 |
| **게이트웨이 핑** (공유기까지 지연 시간) | **켜짐** | 팝오버가 열려 있는 동안에만 2초마다 1회 | 기본 게이트웨이로 ICMP 에코 요청(약 32바이트). ICMP를 쓸 수 없으면 게이트웨이의 TCP 443에 연결했다가 데이터 없이 바로 닫습니다 | 보통은 같은 네트워크의 공유기이므로 인터넷으로 나가지 않습니다. **VPN을 전체 터널로 쓰면 기본 게이트웨이가 VPN 쪽 주소일 수 있으며, 이 경우 VPN 구간의 게이트웨이로 보냅니다** |

- **VPN을 쓰는 경우**: 인터넷 핑과 공인 IP 조회는 다른 앱의 통신과 똑같이 VPN을 거칠 수 있습니다. 이때 상대방은 이 Mac의 공인 IP 대신 VPN 출구 IP를 보게 됩니다.
- 조회한 공인 IP는 저장하지 않으며, 알림 본문에도 넣지 않습니다.
- 인터넷 핑 대상은 설정에서 바꿀 수 있습니다. 바꾸면 1.1.1.1 대신 그 대상이 위 정보를 알게 됩니다.
- 끄거나 바꾸는 곳
  - 인터넷 핑·게이트웨이 핑: **설정 > 인터페이스 > 연결 정보**
  - 공인 IP 조회: **설정 > 개인정보**의 "팝오버에 공인 IP 표시"

### 4. 권한
| 권한 | 왜 필요한가 | 언제 요청하나 | 거부하면 |
|---|---|---|---|
| **위치 서비스** | macOS는 앱이 Wi-Fi 이름(SSID)을 읽을 때 위치 권한을 요구합니다. Meterline은 **Wi-Fi 이름 표시에만** 이 권한을 쓰고, 위치 좌표를 받거나 저장하지 않으며, 공유기 하드웨어 주소(BSSID)도 읽지 않습니다 | 팝오버의 "Wi-Fi 이름 보기" 버튼을 누를 때만 | Wi-Fi 이름만 표시되지 않고 나머지 기능은 그대로 동작합니다 |
| **알림** | 연결 끊김, 저속·고속, 일일 사용량 알림 | 알림을 처음 켤 때만 | 알림이 오지 않습니다 |

### 5. 실행 중인 앱·프로세스 정보
CPU·메모리 섹션에서 앱별 사용량 목록을 열면, 그 목록이 열려 있는 동안 2초마다 이 Mac에서 실행 중인 프로세스의 이름, 실행 파일 경로, CPU·메모리 사용량을 읽어 화면에 보여줍니다. 이 정보는 **이 Mac의 화면에만 표시**하며, 저장하거나 로그에 남기거나 외부로 보내지 않습니다. 다른 프로세스를 종료하거나 바꾸지도 않습니다. 목록을 닫으면 읽기를 멈춥니다.

### 6. 삭제하는 방법
- **사용량 기록만 지우기**: 설정 > 개인정보 > "사용량 기록 모두 삭제…". 지난 400일의 기록, 오늘 누적, 앱이 보관한 백업 사본이 지워지며 되돌릴 수 없습니다. 이번 세션 누적은 앱을 끄면 사라집니다.
- **앱과 모든 데이터 지우기**: Meterline을 종료한 뒤 다음을 휴지통으로 옮깁니다.
  - `/Applications/Meterline.app`
  - `~/Library/Application Support/com.meterlineapp.meterline/`
  - `~/Library/Preferences/com.meterlineapp.meterline.plist`
  - 앱을 지우면 시스템 설정의 로그인 항목에서도 사라집니다. 위치·알림 권한은 시스템 설정 > 개인정보 보호 및 보안에서 지울 수 있습니다.
- Time Machine 같은 시스템 백업에 이미 들어간 사본은 앱에서 지울 수 없습니다.

### 7. 변경과 문의
- 이 안내가 바뀌면 개정일을 고치고 Meterline 배포 페이지와 앱의 정보 창에 반영합니다.
- 문의: Meterline을 내려받은 배포 페이지의 문의 안내를 이용해 주세요.
- 개정일: 2026-12-02

---

## English

### Summary
Meterline shows your Mac's network speed, CPU, and memory in the menu bar. It has no accounts and uses no analytics, tracking, advertising, or crash-reporting tools. With default settings, **nothing is sent to the internet.** Only two features send anything over the internet, and both work only after you turn them on. The gateway ping, which is on by default, goes only to your default gateway (usually the router on your home or office network).

### 1. What we don't collect
- Personal identifiers such as your name, email, account, or device identifiers
- Usage statistics, analytics, advertising identifiers, or crash reports
- Location coordinates
- Websites you visit or the contents of your traffic. Meterline only counts the **number of bytes** passing through your network interfaces.

### 2. What is stored only on this Mac
| Item | Contents | Location |
|---|---|---|
| Settings | Units, display format, menu bar items, alert conditions, ping settings, public IP consent, and similar | `~/Library/Preferences/com.meterlineapp.meterline.plist` |
| Usage history | Hourly download and upload byte counts per interface, plus how long the app was measuring. Kept for **400 days**, then deleted automatically; capped at 30 MB | `~/Library/Application Support/com.meterlineapp.meterline/` (history database and backup copies made by the app) |

- None of this data is sent anywhere.
- Meterline **does not store**: your Wi-Fi network name (SSID), your location, your public IP address, the list of running apps and processes, or ping results. These stay in memory only while they are on screen.
- The macOS system log receives only numeric information such as error numbers, status codes, and byte counts. It never records Wi-Fi names, public IP addresses, ping targets, response times, or process names.

**Moving from the earlier development build**
If this Mac ran the earlier development build (NetPulse, `com.personal.netpulse`), Meterline **asks once** at first launch whether to import its settings and usage history. Data is copied within your Mac only if you agree, and the originals are never deleted or changed. **Settings related to sending data off your Mac (public IP lookup on/off and its consent record, internet ping on/off and its target) are not imported.** Both features stay off after the import; to use them again, you must turn them on and agree yourself.

### 3. What is sent off your Mac
| Feature | Default | When and how often | What is sent | What the other side can learn |
|---|---|---|---|---|
| **Internet ping** (internet latency) | **Off.** Turn it on in the first-launch guide or in Settings | When on, once **every 2 seconds, only while the popover is open.** Nothing is sent while the popover is closed | A fixed-content ICMP echo request (about 32 bytes) to your chosen target (default **1.1.1.1**, Cloudflare). If ICMP is unavailable, a TCP connection to the target's port 443 is opened and closed immediately without sending data | Your Mac's public IP address and the time of the request |
| **Public IP lookup** | **Off.** You see a notice and are asked to agree when you turn it on | When on: at the moment you turn it on, 5 seconds after a network change, and when you open the popover if the last lookup is older than 30 minutes. Automatic lookups happen **at most once every 5 minutes**; "Refresh" at most once every 10 seconds. After a failure, it retries after 1, 2, 4, 8, 16, and 30 minutes, then every 30 minutes | HTTPS requests to `https://api.ipify.org` and `https://api64.ipify.org`. The only request headers are `User-Agent: Meterline/<app version>` (for example `Meterline/1.0.0`) and `Accept: text/plain`. No cookies, accounts, or device identifiers are sent | Your Mac's public IP address, the time of the request, and the Meterline version. The ipify operator states that it does not log visitor information, but it publishes no formal terms of service |
| **Gateway ping** (latency to your router) | **On** | Once every 2 seconds, only while the popover is open | A fixed-content ICMP echo request (about 32 bytes) to your default gateway. If ICMP is unavailable, a TCP connection to the gateway's port 443 is opened and closed immediately without sending data | Usually the router on your own network, so nothing goes to the internet. **With a full-tunnel VPN, the default gateway may be on the VPN side; in that case the ping goes to the VPN's gateway** |

- **If you use a VPN**: the internet ping and public IP lookup may travel through the VPN, like any other app's traffic. The other side then sees the VPN's exit IP instead of your Mac's public IP.
- Your public IP is not stored and is never included in notifications.
- You can change the internet ping target in Settings. If you do, that target instead of 1.1.1.1 learns the information above.
- Where to turn these off or change them
  - Internet ping and gateway ping: **Settings > Interface > Connection Info** (설정 > 인터페이스 > 연결 정보)
  - Public IP lookup: "Show public IP in popover" in **Settings > Privacy** (설정 > 개인정보)

### 4. Permissions
| Permission | Why | When it is requested | If you decline |
|---|---|---|---|
| **Location Services** | macOS requires location permission for an app to read the Wi-Fi network name (SSID). Meterline uses it **only to show the Wi-Fi name**. It never receives or stores location coordinates and does not read the router's hardware address (BSSID) | Only when you click "Show Wi-Fi name" in the popover | Only the Wi-Fi name is hidden; everything else keeps working |
| **Notifications** | Disconnection, slow/fast speed, and daily usage alerts | Only when you first turn on an alert | You won't receive alerts |

### 5. Running apps and processes
When you open the per-app usage list in the CPU or memory section, Meterline reads the name, executable path, and CPU and memory usage of the processes running on this Mac every 2 seconds while the list is open, and shows them on screen. This information is **shown on this Mac's screen only**. It is not stored, logged, or sent anywhere, and Meterline never quits or modifies other processes. Reading stops when you close the list.

### 6. How to delete your data
- **Delete usage history only**: Settings > Privacy > "Delete all usage history…" (설정 > 개인정보 > "사용량 기록 모두 삭제…"). This removes the past 400 days of history, today's totals, and the app's backup copies. It cannot be undone. The current session total disappears when you quit the app.
- **Remove the app and all its data**: quit Meterline, then move these to the Trash:
  - `/Applications/Meterline.app`
  - `~/Library/Application Support/com.meterlineapp.meterline/`
  - `~/Library/Preferences/com.meterlineapp.meterline.plist`
  - Removing the app also removes it from Login Items in System Settings. Location and notification permissions can be reset in System Settings > Privacy & Security.
- Copies already included in system backups such as Time Machine cannot be deleted from the app.

### 7. Changes and contact
- If this notice changes, we will update the revision date and publish the new version on the Meterline download page and in the app's About window.
- Contact: please use the contact information on the page where you downloaded Meterline.
- Last revised: 2026-12-02
