# ASUS Router zapret(tpws) 검열 우회 백업 및 복구 가이드

이 저장소는 ASUS Merlin 공유기에서 **지정한 특정 기기(MAC 주소 기준)**의 트래픽에 대해서만 웹 검열(SNI/DPI 차단)을 자동으로 우회해 주는 `zapret(tpws)` 설정 파일과 자동화 스크립트를 포함하고 있습니다.

공유기가 초기화되거나 새로 설치해야 하는 상황이 발생했을 때, 아래 가이드를 따라 즉시 복구할 수 있습니다.

---

## 📋 시스템 구성 정보

* **우회 대상 기기 (MAC 주소):**
  * Windows PC: `e0:d5:5e:d2:5b:7e`
  * 스마트폰: `a4:75:b9:c1:92:14`
* **우회 기술:** `tpws` (Transparent Proxy) 투명 프록시 모드
* **동작 포트:** 10080 (TCP 리디렉션)
* **우회 옵션:** `--split-pos=host --disorder` (TLS/HTTP 호스트 단에서 패킷 스플릿 및 세그먼트 순서 교란)
* **부가 규칙:** 대상 기기의 UDP 443(QUIC) 차단을 통한 TCP HTTPS 접속 유도

---

## 🛠️ 복구 및 재설치 절차

공유기에 SSH로 접속(포트: `2202` 등 설정값 확인)하여 아래 순서대로 진행합니다.

### 1. 공유기 영속 커스텀 스크립트 활성화
공유기 관리자 웹페이지 설정 또는 SSH 콘솔에서 Merlin 커스텀 스크립트 실행이 활성화되어 있는지 확인합니다.
```bash
nvram set jffs2_scripts=1
nvram commit
```

### 2. zapret 디렉터리 생성 및 tpws 바이너리 배치
`tpws` 바이너리는 공유기의 JFFS 영역에 배치되어야 합니다.
1. 공유기에 디렉터리를 생성합니다:
   ```bash
   mkdir -p /jffs/zapret
   ```
2. 최신 `zapret` 공식 릴리즈(버전: `v72.12` 등)를 다운로드하여 `tpws` 바이너리를 추출합니다:
   ```bash
   # 공유기 임시 공간에서 작업
   cd /tmp
   curl -k -L -o zapret.tar.gz https://github.com/bol-van/zapret/releases/download/v72.12/zapret-v72.12.tar.gz
   tar -xzf zapret.tar.gz
   
   # aarch64(64비트 ARM) 아키텍처용 tpws 바이너리 복사 및 권한 부여
   cp /tmp/zapret-v72.12/binaries/linux-arm64/tpws /jffs/zapret/tpws
   chmod +x /jffs/zapret/tpws
   
   # 임시 파일 정리
   rm -rf /tmp/zapret-v72.12 /tmp/zapret.tar.gz
   ```

### 3. 시작 및 방화벽 스크립트 업로드
이 저장소의 `scripts/` 디렉터리에 있는 두 개의 스크립트 파일을 공유기의 `/jffs/scripts/` 경로에 업로드합니다.

* `services-start`: 공유기 부팅 시 `tpws` 데몬을 자동 기동합니다.
* `firewall-start`: 방화벽 재시작 시 대상 기기(MAC)의 TCP 트래픽을 tpws로 REDIRECT하고 QUIC을 차단합니다.

업로드 후, SSH 콘솔에서 두 스크립트에 **실행 권한**을 반드시 부여합니다:
```bash
chmod +x /jffs/scripts/services-start /jffs/scripts/firewall-start
```

### 4. 최초 수동 기동 및 정상 작동 확인
공유기를 재부팅하거나, SSH 콘솔에서 아래 스크립트들을 직접 실행하여 즉시 활성화합니다:
```bash
# 데몬 기동
/jffs/scripts/services-start

# 방화벽 룰 로딩
/jffs/scripts/firewall-start
```

* **프로세스 확인:** `ps -w | grep tpws` 실행 시 nobody 유저 권한으로 데몬이 돌고 있어야 합니다.
* **방화벽 룰 확인:** `iptables -t nat -L ZAPRET -v -n` 실행 시 대상 MAC 주소 매칭 정보와 REDIRECT 규칙이 정상 로딩되어 있어야 합니다.

---

## ⚠️ 유의 사항
* 스마트폰의 경우, Wi-Fi 상세 설정에서 **"기기 고유 MAC 사용"**으로 지정되어 있는지 확인하세요. (랜덤 MAC 주소로 연결 시 공유기 방화벽 룰이 매칭되지 않아 우회가 작동하지 않습니다.)
