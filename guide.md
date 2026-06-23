# Langfuse 신규 서버 설치 및 설정 가이드

## 1. 환경설정 수정

`.env` 파일에서 아래 항목만 신규 서버 IP에 맞게 수정합니다.

기존

```env
NEXTAUTH_URL=http://10.250.121.100:3000
```

변경 예시

```env
NEXTAUTH_URL=http://신규서버IP:3000
```

예)

```env
NEXTAUTH_URL=http://10.250.121.200:3000
```

※ 나머지 값은 변경하지 않습니다.

---

## 2. 컨테이너 실행

```bash
cd /app/langfuse

docker compose pull
docker compose up -d
```

실행 상태 확인

```bash
docker compose ps
```

---

# Langfuse 초기 설정

## 1. 계정 생성

브라우저 접속

```text
http://서버IP:3000
```

최초 접속 후 **Sign Up** 으로 계정 생성

---

## 2. Organization 및 Project 생성

1. Organization 생성
2. Organization 내 Project 생성

예시

```text
Organization : DAVIS
Project      : DAVIS-DEV
```

---

## 3. API Key 발급

프로젝트 진입 후

```text
Settings
 → API Keys
 → Create New API Key
```

생성 후 아래 값 복사

```text
Public Key (pk-lf-...)
Secret Key (sk-lf-...)
```

※ Secret Key는 생성 시에만 확인 가능

---

# Admin 설정

메뉴

```text
시스템 설정 > 모니터링
```

설정값

| 키                   | 값                |
| ------------------- | ---------------- |
| langfuse_host       | http://서버IP:3000 |
| langfuse_public_key | 발급받은 pk-lf-...   |
| langfuse_secret_key | 발급받은 sk-lf-...   |

예시

```text
langfuse_host       = http://10.250.121.200:3000
langfuse_public_key = pk-lf-xxxxxxxxxxxxxxxx
langfuse_secret_key = sk-lf-xxxxxxxxxxxxxxxx
```

---

# 프로젝트 설정

메뉴

```text
프로젝트 설정 > 모니터링
```

설정

```text
Langfuse Trace 수집 : ON
```

※ 프로젝트별로 설정해야 하며, 활성화된 프로젝트만 Trace가 수집됩니다.

