# 계정 및 데이터 삭제 (Account & Data Deletion)

이 문서는 **TTSTextReader** 앱의 계정 삭제 및 데이터 삭제 요청 방법을 안내합니다.
개발자: kybirdlabs · 문의: kybirdlabs@gmail.com

*This page explains how to delete your account and data for the **TTSTextReader** app.
Developer: kybirdlabs · Contact: kybirdlabs@gmail.com*

---

## 1. 앱에서 직접 삭제하기 (권장)

앱이 설치되어 있고 로그인한 상태라면 앱 안에서 즉시 삭제할 수 있습니다.

1. 앱 하단 **[설정]** 탭 진입
2. **[계정 관리]** 선택
3. **[계정 삭제]** 선택 후 확인

삭제는 즉시 처리되며 별도의 대기 시간이 없습니다.

> **If the app is installed**: open **Settings > Account > Delete account**.
> Deletion is applied immediately.

---

## 2. 앱 없이 삭제 요청하기

앱을 이미 삭제하셨거나 앱에 접근할 수 없는 경우, 이메일로 요청해 주세요.

- **받는 사람**: kybirdlabs@gmail.com
- **제목**: 계정 삭제 요청
- **본문에 포함할 내용**: 앱에서 로그인할 때 사용한 **Google 계정 이메일 주소**

본인 확인 후 **영업일 기준 7일 이내**에 처리하고 완료 사실을 회신해 드립니다.

> **If you have uninstalled the app**: email **kybirdlabs@gmail.com** with the subject
> "Account deletion request" and include the Google account email address you signed in with.
> We verify the request and complete deletion within 7 business days.

---

## 3. 삭제되는 데이터

계정 삭제 시 서버에 저장된 아래 데이터가 **모두 영구 삭제**됩니다.

| 데이터 | 설명 |
|---|---|
| 계정 식별자 | 로그인에 사용된 계정 ID |
| 이메일 주소 | Google 로그인으로 제공된 이메일 |
| 이어읽기 기록 | 동기화된 문서 이름과 마지막으로 읽던 위치 |
| 구독 권한 상태 | 광고 제거 구독의 활성 여부 기록 |

> **Deleted permanently**: account identifier, email address, synced reading positions
> (document names and last read position), and subscription entitlement state.

문서의 **내용 자체는 서버에 저장된 적이 없습니다.** 이어읽기 동기화는 문서 이름과 읽던 위치만 저장하며, 문서 본문은 기기를 벗어나지 않습니다.

> Document contents are never uploaded. Only file names and reading positions are synced.

---

## 4. 삭제되지 않거나 별도로 처리되는 데이터

| 항목 | 처리 방법 |
|---|---|
| 기기에 저장된 데이터 | 앱을 삭제하면 함께 제거됩니다 (설정, 북마크, 내려받은 음성 파일, 도서 파일) |
| Google Play 결제 기록 | Google이 보관하며 개발자가 삭제할 수 없습니다. Google Play 고객센터로 문의하세요 |
| 오류 진단 로그 | 계정과 연결되지 않은 익명 기록으로, 수집 후 최대 90일 뒤 자동 삭제됩니다 |

> Data stored on your device is removed when you uninstall the app. Google Play purchase
> records are retained by Google and cannot be deleted by the developer. Anonymous crash
> diagnostics are not linked to your account and are auto-deleted within 90 days.

---

## 5. 참고

- 계정을 삭제해도 앱은 로그인 없이 계속 사용할 수 있습니다. 문서 열기와 음성 재생은 로그인이 필요하지 않습니다.
- 진행 중인 구독이 있다면 계정 삭제 전에 Google Play에서 구독을 먼저 해지해 주세요. 계정 삭제는 구독을 자동으로 해지하지 않습니다.

> You can keep using the app without an account — reading and text-to-speech do not require
> sign-in. If you have an active subscription, cancel it in Google Play before deleting your
> account; deleting the account does not cancel the subscription.

---

[개인정보처리방침](https://gist.githubusercontent.com/kybird/dfbde65f7f1360d13aa0795819940e4e/raw/privacy_policy.md) | [이용약관](https://gist.githubusercontent.com/kybird/ea2204e3a4784d2d104a92be59cb4e9c/raw/terms_of_service.md) | [고객 지원](./Support.md)
