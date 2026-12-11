# Supported Devices

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

The app knows which iPhone and iPad models have a port that is too slow, and says so before you buy; everything else is checked when the device connects. A device works when it has a USB 3 or Thunderbolt port and the Mac can take one more device. Every device needs iOS, iPadOS or macOS 26 or later.

**Tested** means measured by us; **Expected** means the device meets every requirement but hasn't been measured yet. If you try one, we'd love to hear how it went: [Support](Support.md).

## The Mac running FullChroma Host

It needs a chip with a ProRes engine: M1 Pro, M1 Max, M1 Ultra, or any M2 or later. How many devices it can drive at once depends on the chip.

| Chip | Devices at once |
|---|---|
| M1 | Not supported: no ProRes engine |
| M1 Pro, M2, M2 Pro, M3, M3 Pro, M4, M4 Pro, M5, M5 Pro | 1 |
| M1 Max, M2 Max, M3 Max, M4 Max, M5 Max | 2 |
| M1 Ultra, M2 Ultra, M3 Ultra | 4 |

## iPhone

| iPhone | Best setting | Status |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ, 120 Hz | Tested: 119.7 fps over 4 minutes |
| iPhone 18 Pro | 120 Hz | Expected |
| iPhone Duo | ProRes 4444 XQ, 120 Hz | Tested: 118.5 fps on the inner screen; folded and unfolded both work |
| iPhone 15 Pro to 17 Pro, and Pro Max | 120 Hz | Expected |
| iPhone 15, 16 and 17, their Plus models, Air, 16e and 17e | — | Not supported: USB 2 port |
| iPhone 14 and earlier | — | Not supported: Lightning |

## iPad

An iPad connects to the Mac over USB at up to 10 Gb/s, with a Thunderbolt cable as with a USB-C cable. 40 Gb/s is only between two Macs.

| iPad | Best setting | Status |
|---|---|---|
| iPad Pro M1 (2021) | ProRes 4444 XQ, 60 Hz | Tested: 58.9 fps in the 1-minute test |
| iPad Pro M2, M4, M5 | 120 Hz | Expected |
| iPad Air M2 and later | 60 Hz | Expected |
| iPad mini (A17 Pro) | 60 Hz | Expected |
| iPad (A16) and earlier | — | Not supported: USB 2 port |

## Mac as the display

Any Mac with Apple silicon, connected with a Thunderbolt 3, 4 or 5 cable or a USB4 cable. The two Macs link at up to 40 Gb/s.

| Mac | Status |
|---|---|
| MacBook Air 13″ M2 | Tested over Thunderbolt: ProRes 4444 XQ at 60 Hz, 59.9 fps |
| MacBook Pro 16″ M4 Pro | Expected over Thunderbolt; with the Host on the same Mac, XQ at 120 Hz reached 117 fps |
| Other Macs with Apple silicon | Expected |

## Cables

| Between | Cable |
|---|---|
| Mac and iPhone | A Thunderbolt cable or a USB-C cable rated 10 Gb/s or faster. The cable that came with iPhone is too slow |
| Mac and iPad | A Thunderbolt cable or a USB-C cable rated 10 Gb/s or faster. Either way the iPad connects over USB, at up to 10 Gb/s |
| Mac and Mac | A Thunderbolt 3, 4 or 5 cable or a USB4 cable. A regular USB-C cable can't connect two Macs |

---

# 支持的设备

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

App 知道哪些 iPhone 和 iPad 机型的接口太慢，会在购买前说明；其余的在设备连接时逐台检查。只要设备有 USB 3 或雷雳接口，而且 Mac 还能再带一台设备，就能用。所有设备都需要 iOS、iPadOS 或 macOS 26 或更新。

**已测**表示我们实际测过；**应可用**表示满足所有条件、但还没实测。如果你试了，欢迎告诉我们结果：[支持](Support.md)。

## 运行 FullChroma Host 的 Mac

需要搭载带 ProRes 引擎的芯片：M1 Pro、M1 Max、M1 Ultra，或 M2 及更新的任意芯片。能同时连接几台设备，取决于芯片。

| 芯片 | 同时连接 |
|---|---|
| M1 | 不支持：没有 ProRes 引擎 |
| M1 Pro、M2、M2 Pro、M3、M3 Pro、M4、M4 Pro、M5、M5 Pro | 1 台 |
| M1 Max、M2 Max、M3 Max、M4 Max、M5 Max | 2 台 |
| M1 Ultra、M2 Ultra、M3 Ultra | 4 台 |

## iPhone

| iPhone | 最佳设置 | 状态 |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ，120 Hz | 已测：4 分钟平均 119.7 fps |
| iPhone 18 Pro | 120 Hz | 应可用 |
| iPhone Duo | ProRes 4444 XQ，120 Hz | 已测：内屏 118.5 fps；折叠和展开都可用 |
| iPhone 15 Pro 到 17 Pro，及 Pro Max | 120 Hz | 应可用 |
| iPhone 15、16、17 及其 Plus 机型，iPhone Air、16e、17e | — | 不支持：USB 2 接口 |
| iPhone 14 及更早 | — | 不支持：Lightning 接口 |

## iPad

iPad 通过 USB 以最高 10 Gb/s 连接 Mac，用雷雳连接线也一样。40 Gb/s 只在两台 Mac 之间。

| iPad | 最佳设置 | 状态 |
|---|---|---|
| iPad Pro M1（2021） | ProRes 4444 XQ，60 Hz | 已测：1 分钟测试 58.9 fps |
| iPad Pro M2、M4、M5 | 120 Hz | 应可用 |
| iPad Air M2 及更新 | 60 Hz | 应可用 |
| iPad mini（A17 Pro） | 60 Hz | 应可用 |
| iPad（A16）及更早 | — | 不支持：USB 2 接口 |

## 当显示器的 Mac

任何搭载 Apple 芯片的 Mac，用雷雳 3、4、5 或 USB4 连接线连接，两台 Mac 以最高 40 Gb/s 连接。

| Mac | 状态 |
|---|---|
| MacBook Air 13″ M2 | 已测（雷雳）：ProRes 4444 XQ，60 Hz，59.9 fps |
| MacBook Pro 16″ M4 Pro | 应可用（雷雳）；Host 装在同一台 Mac 上时测得 XQ 120 Hz、117 fps |
| 其他搭载 Apple 芯片的 Mac | 应可用 |

## 连接线

| 连接 | 连接线 |
|---|---|
| Mac 和 iPhone | 雷雳连接线或 10 Gb/s 及以上的 USB-C 连接线。iPhone 随附的连接线速度不够 |
| Mac 和 iPad | 雷雳连接线或 10 Gb/s 及以上的 USB-C 连接线。两种线都是通过 USB 连接，最高 10 Gb/s |
| Mac 和 Mac | 雷雳 3、4、5 或 USB4 连接线。普通 USB-C 连接线无法连接两台 Mac |

---

# 支援的裝置

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

App 知道哪些 iPhone 和 iPad 機型的連接埠太慢，會在購買前告知；其餘的在裝置連接時逐一檢查。只要裝置具備 USB 3 或 Thunderbolt 連接埠，而且 Mac 還能再連接一部裝置，就能使用。所有裝置都需要 iOS、iPadOS 或 macOS 26 或以上版本。

**已測試**表示我們實際測量過；**應可使用**表示裝置符合所有條件，但尚未實測。如果你試過，歡迎告訴我們結果：[支援](Support.md)。

## 執行 FullChroma Host 的 Mac

需要具備 ProRes 引擎的晶片：M1 Pro、M1 Max、M1 Ultra，或任何 M2 及後續晶片。能同時連接幾部裝置，取決於晶片。

| 晶片 | 同時連接 |
|---|---|
| M1 | 不支援：沒有 ProRes 引擎 |
| M1 Pro、M2、M2 Pro、M3、M3 Pro、M4、M4 Pro、M5、M5 Pro | 1 部 |
| M1 Max、M2 Max、M3 Max、M4 Max、M5 Max | 2 部 |
| M1 Ultra、M2 Ultra、M3 Ultra | 4 部 |

## iPhone

| iPhone | 最佳設定 | 狀態 |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ，120 Hz | 已測試：4 分鐘平均 119.7 fps |
| iPhone 18 Pro | 120 Hz | 應可使用 |
| iPhone Duo | ProRes 4444 XQ，120 Hz | 已測試：內側螢幕 118.5 fps；摺疊和展開都能使用 |
| iPhone 15 Pro 至 17 Pro，以及 Pro Max | 120 Hz | 應可使用 |
| iPhone 15、16、17 及其 Plus 機型，iPhone Air、16e、17e | — | 不支援：USB 2 連接埠 |
| iPhone 14 及更早機型 | — | 不支援：Lightning 連接埠 |

## iPad

iPad 透過 USB 以最高 10 Gb/s 連接 Mac，使用 Thunderbolt 連接線也是一樣。40 Gb/s 只適用於兩台 Mac 之間。

| iPad | 最佳設定 | 狀態 |
|---|---|---|
| iPad Pro M1（2021） | ProRes 4444 XQ，60 Hz | 已測試：1 分鐘測試 58.9 fps |
| iPad Pro M2、M4、M5 | 120 Hz | 應可使用 |
| iPad Air M2 及後續機型 | 60 Hz | 應可使用 |
| iPad mini（A17 Pro） | 60 Hz | 應可使用 |
| iPad（A16）及更早機型 | — | 不支援：USB 2 連接埠 |

## 當作顯示器的 Mac

任何搭載 Apple 晶片的 Mac，以 Thunderbolt 3、4、5 或 USB4 連接線連接，兩台 Mac 以最高 40 Gb/s 連線。

| Mac | 狀態 |
|---|---|
| MacBook Air 13″ M2 | 已測試（Thunderbolt）：ProRes 4444 XQ，60 Hz，59.9 fps |
| MacBook Pro 16″ M4 Pro | 應可使用（Thunderbolt）；Host 在同一台 Mac 上時，XQ 120 Hz 測得 117 fps |
| 其他搭載 Apple 晶片的 Mac | 應可使用 |

## 連接線

| 連接 | 連接線 |
|---|---|
| Mac 和 iPhone | Thunderbolt 連接線或 10 Gb/s 以上的 USB-C 連接線。iPhone 隨附的連接線速度不夠快 |
| Mac 和 iPad | Thunderbolt 連接線或 10 Gb/s 以上的 USB-C 連接線。無論哪一種，iPad 都是透過 USB 連接，最高 10 Gb/s |
| Mac 和 Mac | Thunderbolt 3、4、5 或 USB4 連接線。一般 USB-C 連接線無法連接兩台 Mac |

---

# 対応デバイス

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

アプリは、どの iPhone と iPad のモデルのポートが遅すぎるかを把握していて、購入前にそれを伝えます。それ以外のデバイスは、接続したときに確認します。USB 3 または Thunderbolt ポートがあり、Mac 側でもう 1 台接続できる余裕があれば、そのデバイスで使えます。どのデバイスにも iOS、iPadOS、または macOS 26 以降が必要です。

**テスト済み**は私たちが実際に測定したもの、**対応見込み**はすべての要件を満たしているものの、まだ測定していないものです。お試しいただいた場合は、ぜひ結果をお知らせください：[サポート](Support.md)。

## FullChroma Host を動かす Mac

ProRes エンジンを搭載したチップ（M1 Pro、M1 Max、M1 Ultra、または M2 以降）が必要です。同時に使えるデバイスの台数は、チップによって決まります。

| チップ | 同時に使える台数 |
|---|---|
| M1 | 非対応：ProRes エンジンなし |
| M1 Pro、M2、M2 Pro、M3、M3 Pro、M4、M4 Pro、M5、M5 Pro | 1 台 |
| M1 Max、M2 Max、M3 Max、M4 Max、M5 Max | 2 台 |
| M1 Ultra、M2 Ultra、M3 Ultra | 4 台 |

## iPhone

| iPhone | 最適な設定 | 状況 |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ、120 Hz | テスト済み：4 分間で平均 119.7 fps |
| iPhone 18 Pro | 120 Hz | 対応見込み |
| iPhone Duo | ProRes 4444 XQ、120 Hz | テスト済み：内側の画面で 118.5 fps。折りたたんだ状態でも開いた状態でも使えます |
| iPhone 15 Pro～17 Pro、および Pro Max | 120 Hz | 対応見込み |
| iPhone 15、16、17 とそれぞれの Plus モデル、iPhone Air、16e、17e | — | 非対応：USB 2 ポート |
| iPhone 14 以前 | — | 非対応：Lightning |

## iPad

iPad は USB 経由で最大 10 Gb/s で Mac に接続します。Thunderbolt ケーブルでも USB-C ケーブルでも同じです。40 Gb/s は 2 台の Mac の間でのみ使われます。

| iPad | 最適な設定 | 状況 |
|---|---|---|
| iPad Pro M1（2021） | ProRes 4444 XQ、60 Hz | テスト済み：1 分間のテストで 58.9 fps |
| iPad Pro M2、M4、M5 | 120 Hz | 対応見込み |
| iPad Air M2 以降 | 60 Hz | 対応見込み |
| iPad mini（A17 Pro） | 60 Hz | 対応見込み |
| iPad（A16）以前 | — | 非対応：USB 2 ポート |

## ディスプレイにする Mac

Apple シリコンを搭載した Mac なら機種を問わず、Thunderbolt 3、4、5 ケーブルか USB4 ケーブルで接続します。2 台の Mac は最大 40 Gb/s でつながります。

| Mac | 状況 |
|---|---|
| MacBook Air 13″ M2 | Thunderbolt でテスト済み：ProRes 4444 XQ、60 Hz で 59.9 fps |
| MacBook Pro 16″ M4 Pro | Thunderbolt で対応見込み。同じ Mac で Host を動かした場合、XQ、120 Hz で 117 fps に達しました |
| Apple シリコンを搭載したそのほかの Mac | 対応見込み |

## ケーブル

| 接続 | ケーブル |
|---|---|
| Mac と iPhone | Thunderbolt ケーブルか、10 Gb/s 以上に対応した USB-C ケーブル。iPhone に付属のケーブルでは速度が足りません |
| Mac と iPad | Thunderbolt ケーブルか、10 Gb/s 以上に対応した USB-C ケーブル。どちらの場合も iPad は USB 経由で、最大 10 Gb/s で接続します |
| Mac と Mac | Thunderbolt 3、4、5 ケーブルか USB4 ケーブル。通常の USB-C ケーブルでは 2 台の Mac を接続できません |

---

# 지원 기기

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

앱은 어떤 iPhone과 iPad 모델의 포트가 너무 느린지 알고 있어 구입 전에 알려 드리며, 그 밖의 기기는 연결할 때 확인합니다. USB 3 또는 Thunderbolt 포트가 있고, Mac이 기기를 하나 더 연결할 수 있으면 작동합니다. 모든 기기에는 iOS, iPadOS 또는 macOS 26 이상이 필요합니다.

**테스트됨**은 직접 측정했다는 뜻이고, **지원 예상**은 모든 요구 사항을 충족하지만 아직 측정하지 않았다는 뜻입니다. 직접 사용해 보셨다면 결과를 알려 주세요: [지원](Support.md).

## FullChroma Host를 실행하는 Mac

ProRes 엔진이 있는 칩, 즉 M1 Pro, M1 Max, M1 Ultra 또는 M2 이후의 칩이 필요합니다. 동시에 연결할 수 있는 기기 수는 칩에 따라 다릅니다.

| 칩 | 동시 연결 기기 수 |
|---|---|
| M1 | 지원 안 함: ProRes 엔진 없음 |
| M1 Pro, M2, M2 Pro, M3, M3 Pro, M4, M4 Pro, M5, M5 Pro | 1대 |
| M1 Max, M2 Max, M3 Max, M4 Max, M5 Max | 2대 |
| M1 Ultra, M2 Ultra, M3 Ultra | 4대 |

## iPhone

| iPhone | 최적 설정 | 상태 |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ, 120Hz | 테스트됨: 4분 평균 119.7 fps |
| iPhone 18 Pro | 120Hz | 지원 예상 |
| iPhone Duo | ProRes 4444 XQ, 120Hz | 테스트됨: 내부 화면 118.5 fps, 접은 상태와 펼친 상태 모두 작동 |
| iPhone 15 Pro부터 17 Pro까지, Pro Max 포함 | 120Hz | 지원 예상 |
| iPhone 15, 16, 17 및 각 Plus 모델, iPhone Air, 16e, 17e | — | 지원 안 함: USB 2 포트 |
| iPhone 14 및 이전 모델 | — | 지원 안 함: Lightning |

## iPad

iPad는 Thunderbolt 케이블을 쓰든 USB-C 케이블을 쓰든 USB로 최대 10Gb/s의 속도로 Mac에 연결합니다. 40Gb/s는 두 Mac 사이에서만 사용됩니다.

| iPad | 최적 설정 | 상태 |
|---|---|---|
| iPad Pro M1(2021) | ProRes 4444 XQ, 60Hz | 테스트됨: 1분 테스트 58.9 fps |
| iPad Pro M2, M4, M5 | 120Hz | 지원 예상 |
| iPad Air M2 및 이후 모델 | 60Hz | 지원 예상 |
| iPad mini(A17 Pro) | 60Hz | 지원 예상 |
| iPad(A16) 및 이전 모델 | — | 지원 안 함: USB 2 포트 |

## 디스플레이로 쓰는 Mac

Apple 실리콘이 탑재된 모든 Mac을 Thunderbolt 3, 4, 5 케이블이나 USB4 케이블로 연결합니다. 두 Mac은 최대 40Gb/s로 연결됩니다.

| Mac | 상태 |
|---|---|
| MacBook Air 13″ M2 | Thunderbolt로 테스트됨: ProRes 4444 XQ, 60Hz, 59.9 fps |
| MacBook Pro 16″ M4 Pro | Thunderbolt로 지원 예상. 같은 Mac에서 Host를 실행했을 때 XQ 120Hz에서 117 fps 도달 |
| Apple 실리콘이 탑재된 기타 Mac | 지원 예상 |

## 케이블

| 연결 | 케이블 |
|---|---|
| Mac과 iPhone | Thunderbolt 케이블이나 10Gb/s 이상의 USB-C 케이블. iPhone과 함께 제공된 케이블은 속도가 너무 느립니다 |
| Mac과 iPad | Thunderbolt 케이블이나 10Gb/s 이상의 USB-C 케이블. 어느 쪽이든 iPad는 USB로 최대 10Gb/s의 속도로 연결됩니다 |
| Mac과 Mac | Thunderbolt 3, 4, 5 케이블이나 USB4 케이블. 일반 USB-C 케이블로는 두 Mac을 연결할 수 없습니다 |

---

# Unterstützte Geräte

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

Die App weiß, welche iPhone- und iPad-Modelle einen zu langsamen Anschluss haben, und sagt es dir vor dem Kauf; alles andere wird geprüft, sobald das Gerät verbunden ist. Ein Gerät funktioniert, wenn es einen USB-3- oder Thunderbolt-Anschluss hat und der Mac noch ein weiteres Gerät versorgen kann. Jedes Gerät braucht iOS, iPadOS oder macOS 26 oder neuer.

**Getestet** heißt, dass wir es gemessen haben; **Erwartet** heißt, dass das Gerät alle Voraussetzungen erfüllt, aber noch nicht gemessen wurde. Wenn du eines ausprobierst, freuen wir uns über deine Erfahrung: [Support](Support.md).

## Der Mac mit FullChroma Host

Er braucht einen Chip mit ProRes-Engine: M1 Pro, M1 Max, M1 Ultra oder M2 und neuer. Wie viele Geräte er gleichzeitig versorgen kann, hängt vom Chip ab.

| Chip | Geräte gleichzeitig |
|---|---|
| M1 | Nicht unterstützt: keine ProRes-Engine |
| M1 Pro, M2, M2 Pro, M3, M3 Pro, M4, M4 Pro, M5, M5 Pro | 1 |
| M1 Max, M2 Max, M3 Max, M4 Max, M5 Max | 2 |
| M1 Ultra, M2 Ultra, M3 Ultra | 4 |

## iPhone

| iPhone | Beste Einstellung | Status |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ, 120 Hz | Getestet: 119,7 fps über 4 Minuten |
| iPhone 18 Pro | 120 Hz | Erwartet |
| iPhone Duo | ProRes 4444 XQ, 120 Hz | Getestet: 118,5 fps auf dem Innenbildschirm; funktioniert zu- und aufgeklappt |
| iPhone 15 Pro bis 17 Pro sowie Pro Max | 120 Hz | Erwartet |
| iPhone 15, 16 und 17, ihre Plus-Modelle, Air, 16e und 17e | — | Nicht unterstützt: USB-2-Anschluss |
| iPhone 14 und älter | — | Nicht unterstützt: Lightning |

## iPad

Ein iPad verbindet sich über USB mit bis zu 10 Gbit/s mit dem Mac, mit einem Thunderbolt-Kabel genauso wie mit einem USB-C-Kabel. 40 Gbit/s gibt es nur zwischen zwei Macs.

| iPad | Beste Einstellung | Status |
|---|---|---|
| iPad Pro M1 (2021) | ProRes 4444 XQ, 60 Hz | Getestet: 58,9 fps im 1-Minuten-Test |
| iPad Pro M2, M4, M5 | 120 Hz | Erwartet |
| iPad Air M2 und neuer | 60 Hz | Erwartet |
| iPad mini (A17 Pro) | 60 Hz | Erwartet |
| iPad (A16) und älter | — | Nicht unterstützt: USB-2-Anschluss |

## Mac als Display

Jeder Mac mit Apple Chip, verbunden mit einem Thunderbolt 3-, 4- oder 5-Kabel oder einem USB4-Kabel. Die beiden Macs verbinden sich mit bis zu 40 Gbit/s.

| Mac | Status |
|---|---|
| MacBook Air 13″ M2 | Getestet über Thunderbolt: ProRes 4444 XQ bei 60 Hz, 59,9 fps |
| MacBook Pro 16″ M4 Pro | Erwartet über Thunderbolt; mit dem Host auf demselben Mac erreichte XQ bei 120 Hz 117 fps |
| Andere Macs mit Apple Chip | Erwartet |

## Kabel

| Verbindung | Kabel |
|---|---|
| Mac und iPhone | Ein Thunderbolt-Kabel oder ein USB-C-Kabel mit mindestens 10 Gbit/s. Das mit dem iPhone gelieferte Kabel ist zu langsam |
| Mac und iPad | Ein Thunderbolt-Kabel oder ein USB-C-Kabel mit mindestens 10 Gbit/s. In beiden Fällen verbindet sich das iPad über USB, mit bis zu 10 Gbit/s |
| Mac und Mac | Ein Thunderbolt 3-, 4- oder 5-Kabel oder ein USB4-Kabel. Ein normales USB-C-Kabel kann keine zwei Macs verbinden |

---

# Appareils compatibles

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

L’app sait quels modèles d’iPhone et d’iPad ont un port trop lent, et l’indique avant l’achat ; tout le reste est vérifié au branchement de l’appareil. Un appareil fonctionne s’il a un port USB 3 ou Thunderbolt et si le Mac peut encore alimenter un appareil de plus. Tous les appareils nécessitent iOS, iPadOS ou macOS 26 ou ultérieur.

**Testé** signifie mesuré par nous ; **Devrait fonctionner** signifie que l’appareil remplit toutes les conditions mais n’a pas encore été mesuré. Si vous en essayez un, nous serions ravis de connaître le résultat : [Assistance](Support.md).

## Le Mac qui exécute FullChroma Host

Il doit avoir une puce dotée d’un moteur ProRes : M1 Pro, M1 Max, M1 Ultra ou toute puce M2 ou ultérieure. Le nombre d’appareils qu’il peut alimenter à la fois dépend de la puce.

| Puce | Appareils à la fois |
|---|---|
| M1 | Non compatible : pas de moteur ProRes |
| M1 Pro, M2, M2 Pro, M3, M3 Pro, M4, M4 Pro, M5, M5 Pro | 1 |
| M1 Max, M2 Max, M3 Max, M4 Max, M5 Max | 2 |
| M1 Ultra, M2 Ultra, M3 Ultra | 4 |

## iPhone

| iPhone | Meilleur réglage | État |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ, 120 Hz | Testé : 119,7 fps sur 4 minutes |
| iPhone 18 Pro | 120 Hz | Devrait fonctionner |
| iPhone Duo | ProRes 4444 XQ, 120 Hz | Testé : 118,5 fps sur l’écran intérieur ; fonctionne plié comme déplié |
| iPhone 15 Pro à 17 Pro, et Pro Max | 120 Hz | Devrait fonctionner |
| iPhone 15, 16 et 17, leurs modèles Plus, Air, 16e et 17e | — | Non compatible : port USB 2 |
| iPhone 14 et modèles antérieurs | — | Non compatible : Lightning |

## iPad

Un iPad se connecte au Mac en USB à 10 Gbit/s maximum, avec un câble Thunderbolt comme avec un câble USB-C. Le débit de 40 Gbit/s n’est possible qu’entre deux Mac.

| iPad | Meilleur réglage | État |
|---|---|---|
| iPad Pro M1 (2021) | ProRes 4444 XQ, 60 Hz | Testé : 58,9 fps au test d’une minute |
| iPad Pro M2, M4, M5 | 120 Hz | Devrait fonctionner |
| iPad Air M2 et ultérieurs | 60 Hz | Devrait fonctionner |
| iPad mini (A17 Pro) | 60 Hz | Devrait fonctionner |
| iPad (A16) et modèles antérieurs | — | Non compatible : port USB 2 |

## Mac servant d’écran

N’importe quel Mac à puce Apple, relié par un câble Thunderbolt 3, 4 ou 5, ou un câble USB4. Les deux Mac sont reliés à 40 Gbit/s maximum.

| Mac | État |
|---|---|
| MacBook Air 13″ M2 | Testé en Thunderbolt : ProRes 4444 XQ à 60 Hz, 59,9 fps |
| MacBook Pro 16″ M4 Pro | Devrait fonctionner en Thunderbolt ; avec Host sur le même Mac, XQ à 120 Hz a atteint 117 fps |
| Autres Mac à puce Apple | Devrait fonctionner |

## Câbles

| Entre | Câble |
|---|---|
| Mac et iPhone | Un câble Thunderbolt ou un câble USB-C à 10 Gbit/s ou plus. Le câble fourni avec l’iPhone est trop lent |
| Mac et iPad | Un câble Thunderbolt ou un câble USB-C à 10 Gbit/s ou plus. Dans les deux cas, l’iPad se connecte en USB, à 10 Gbit/s maximum |
| Mac et Mac | Un câble Thunderbolt 3, 4 ou 5, ou un câble USB4. Un câble USB-C ordinaire ne peut pas relier deux Mac |

---

# Dispositivos compatibles

[English](#supported-devices) · [简体中文](#支持的设备) · [繁體中文](#支援的裝置) · [日本語](#対応デバイス) · [한국어](#지원-기기) · [Deutsch](#unterstützte-geräte) · [Français](#appareils-compatibles) · [Español](#dispositivos-compatibles)

La app sabe qué modelos de iPhone y iPad tienen un puerto demasiado lento, y lo indica antes de que compres; todo lo demás se comprueba al conectar el dispositivo. Un dispositivo funciona si tiene un puerto USB 3 o Thunderbolt y el Mac todavía puede usar un dispositivo más. Todos los dispositivos necesitan iOS, iPadOS o macOS 26 o posterior.

**Probado** significa que lo hemos medido nosotros; **Previsto** significa que el dispositivo cumple todos los requisitos pero aún no se ha medido. Si pruebas uno, nos encantará saber cómo te ha ido: [Soporte](Support.md).

## El Mac con FullChroma Host

Necesita un chip con motor ProRes: M1 Pro, M1 Max, M1 Ultra o cualquier M2 o posterior. El número de dispositivos que puede usar a la vez depende del chip.

| Chip | Dispositivos a la vez |
|---|---|
| M1 | No compatible: no tiene motor ProRes |
| M1 Pro, M2, M2 Pro, M3, M3 Pro, M4, M4 Pro, M5, M5 Pro | 1 |
| M1 Max, M2 Max, M3 Max, M4 Max, M5 Max | 2 |
| M1 Ultra, M2 Ultra, M3 Ultra | 4 |

## iPhone

| iPhone | Mejor ajuste | Estado |
|---|---|---|
| iPhone 18 Pro Max | ProRes 4444 XQ, 120 Hz | Probado: 119.7 fps durante 4 minutos |
| iPhone 18 Pro | 120 Hz | Previsto |
| iPhone Duo | ProRes 4444 XQ, 120 Hz | Probado: 118.5 fps en la pantalla interior; funciona tanto plegado como desplegado |
| Del iPhone 15 Pro al 17 Pro, y los Pro Max | 120 Hz | Previsto |
| iPhone 15, 16 y 17, sus modelos Plus, iPhone Air, 16e y 17e | — | No compatible: puerto USB 2 |
| iPhone 14 y anteriores | — | No compatible: Lightning |

## iPad

El iPad se conecta al Mac por USB a hasta 10 Gb/s, tanto con un cable Thunderbolt como con un cable USB-C. Los 40 Gb/s solo existen entre dos Mac.

| iPad | Mejor ajuste | Estado |
|---|---|---|
| iPad Pro M1 (2021) | ProRes 4444 XQ, 60 Hz | Probado: 58.9 fps en la prueba de 1 minuto |
| iPad Pro M2, M4, M5 | 120 Hz | Previsto |
| iPad Air M2 y posteriores | 60 Hz | Previsto |
| iPad mini (A17 Pro) | 60 Hz | Previsto |
| iPad (A16) y anteriores | — | No compatible: puerto USB 2 |

## Mac como pantalla

Cualquier Mac con chip de Apple, conectado con un cable Thunderbolt 3, 4 o 5, o un cable USB4. Los dos Mac se conectan a hasta 40 Gb/s.

| Mac | Estado |
|---|---|
| MacBook Air 13″ M2 | Probado por Thunderbolt: ProRes 4444 XQ a 60 Hz, 59.9 fps |
| MacBook Pro 16″ M4 Pro | Previsto por Thunderbolt; con el Host en el mismo Mac, XQ a 120 Hz alcanzó 117 fps |
| Otros Mac con chip de Apple | Previsto |

## Cables

| Entre | Cable |
|---|---|
| Mac y iPhone | Un cable Thunderbolt o un cable USB-C de 10 Gb/s o más. El cable incluido con el iPhone es demasiado lento |
| Mac y iPad | Un cable Thunderbolt o un cable USB-C de 10 Gb/s o más. En ambos casos, el iPad se conecta por USB, a hasta 10 Gb/s |
| Mac y Mac | Un cable Thunderbolt 3, 4 o 5, o un cable USB4. Un cable USB-C normal no sirve para conectar dos Mac |
