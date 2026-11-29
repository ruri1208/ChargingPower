# ChargingPower

**Swift 6.2+** · **iOS 26.0+** · **License: MIT**

---

## 🌐 Introduction / 專案簡介 / 项目简介 / はじめに

### English

ChargingPower is a lightweight iOS USB-C charging monitor built with SwiftUI. It displays real-time USB-C input voltage, current, and power using available hardware sensor readings.

Featuring a clean monitoring interface, a 60-second power chart, and an all-time peak power record, ChargingPower focuses on presenting meaningful charging data without unnecessary estimates or unverified metrics.

### 繁體中文

ChargingPower 是一款基於 SwiftUI 開發的輕量級 iOS USB-C 充電監測工具。透過裝置可取得的硬體感測器資料，即時顯示 USB-C 輸入電壓、電流與功率。

提供簡潔的監測介面、最近 60 秒功率圖表，以及歷史最高功率紀錄。專案專注於呈現具有實際參考價值的充電數據，不刻意加入不必要的估算值或未經驗證的指標。

### 简体中文

ChargingPower 是一款基于 SwiftUI 开发的轻量级 iOS USB-C 充电监测工具。通过设备可获取的硬件传感器数据，实时显示 USB-C 输入电压、电流与功率。

提供简洁的监测界面、最近 60 秒功率图表，以及历史最高功率记录。项目专注于呈现具有实际参考价值的充电数据，不刻意加入不必要的估算值或未经验证的指标。

### 日本語

ChargingPower は、SwiftUI で開発された軽量な iOS USB-C 充電モニターです。デバイスから取得可能なハードウェアセンサーのデータを利用して、USB-C 入力電圧・電流・電力をリアルタイムで表示します。

シンプルなモニタリング画面、直近 60 秒間の電力グラフ、過去最高電力の記録機能を搭載しています。不必要な推定値や未検証の指標を追加せず、実用的で意味のある充電データの表示を重視しています。

---

## ⚠️ Disclaimer / 免責聲明 / 免责声明 / 免責事項

### English

This project is an experimental open-source project intended for educational, research, and personal use.

- Device compatibility has not been fully verified across all iPhone and iPad models.
- Sensor availability, accuracy, and behavior may vary depending on the device model and iOS version.
- USB-C input power is calculated from the reported voltage and current readings.
- USB-C input power does not represent the exact power absorbed by the battery.
- Some devices may report missing, zero, unexpected, or inaccurate sensor values.
- This project does not guarantee measurement accuracy or universal device compatibility.

Use at your own risk.

### 繁體中文

本專案為實驗性開源專案，主要供教育、研究及個人使用。

- 尚未完成所有 iPhone 與 iPad 機型的相容性測試。
- 感測器的可用性、準確度及運作方式可能因裝置型號與 iOS 版本而異。
- USB-C 輸入功率是根據裝置回報的電壓與電流計算得出。
- USB-C 輸入功率不等於電池實際吸收的功率。
- 部分裝置可能回報缺失、零值、異常或不準確的感測器數據。
- 本專案不保證測量結果的絕對準確性，也不保證所有裝置均相容。

使用者須自行承擔使用風險。

### 简体中文

本项目为实验性开源项目，主要供教育、研究及个人使用。

- 尚未完成所有 iPhone 与 iPad 机型的兼容性测试。
- 传感器的可用性、准确度及运行方式可能因设备型号与 iOS 版本而异。
- USB-C 输入功率是根据设备报告的电压与电流计算得出。
- USB-C 输入功率不等于电池实际吸收的功率。
- 部分设备可能报告缺失、零值、异常或不准确的传感器数据。
- 本项目不保证测量结果的绝对准确性，也不保证所有设备均兼容。

使用者须自行承担使用风险。

### 日本語

本プロジェクトは、教育・研究・個人利用を目的とした実験的なオープンソースプロジェクトです。

- すべての iPhone および iPad モデルでの互換性は検証されていません。
- センサーの利用可能性、精度、動作はデバイスのモデルや iOS のバージョンによって異なる場合があります。
- USB-C 入力電力は、デバイスから報告された電圧と電流に基づいて計算されます。
- USB-C 入力電力は、バッテリーが実際に吸収する電力と同じではありません。
- 一部のデバイスでは、センサー値が取得できない、ゼロになる、異常値や不正確な値が報告される場合があります。
- 本プロジェクトは測定精度やすべてのデバイスとの互換性を保証するものではありません。

ご利用は自己責任でお願いします。

---

## 🚀 Features / 專案特點 / 项目特点 / 主な機能

### English

- **Real-Time USB-C Monitoring:** Displays USB-C input voltage, current, and power in real time.
- **Live Power Calculation:** Calculates input power using voltage × current.
- **60-Second Power Chart:** Visualizes recent power fluctuations with a continuously updated chart.
- **All-Time Peak Record:** Automatically saves the highest recorded input power, including its corresponding voltage and current.
- **Persistent Record Storage:** Preserves the peak power record across app launches.
- **Minimalist SwiftUI Interface:** A clean, modern interface focused on essential charging information.

### 繁體中文

- **即時 USB-C 監測：** 即時顯示 USB-C 輸入電壓、電流與功率。
- **即時功率計算：** 透過電壓 × 電流計算輸入功率。
- **60 秒功率圖表：** 持續更新圖表，呈現最近 60 秒的功率變化。
- **歷史最高功率紀錄：** 自動保存最高輸入功率，以及當時對應的電壓與電流。
- **紀錄持久保存：** 關閉或重新開啟 App 後，仍會保留最高功率紀錄。
- **簡約 SwiftUI 介面：** 以現代化、簡潔的設計呈現必要的充電資訊。

### 简体中文

- **实时 USB-C 监测：** 实时显示 USB-C 输入电压、电流与功率。
- **实时功率计算：** 通过电压 × 电流计算输入功率。
- **60 秒功率图表：** 持续更新图表，呈现最近 60 秒的功率变化。
- **历史最高功率记录：** 自动保存最高输入功率，以及当时对应的电压与电流。
- **记录持久保存：** 关闭或重新打开 App 后，仍会保留最高功率记录。
- **简约 SwiftUI 界面：** 以现代化、简洁的设计呈现必要的充电信息。

### 日本語

- **リアルタイム USB-C モニタリング：** USB-C 入力電圧・電流・電力をリアルタイムで表示。
- **リアルタイム電力計算：** 電圧 × 電流によって入力電力を計算。
- **60 秒間の電力グラフ：** 直近 60 秒間の電力変化を継続的に可視化。
- **過去最高電力の記録：** 最高入力電力と、その時点の電圧・電流を自動保存。
- **記録の永続保存：** アプリを終了・再起動しても最高電力の記録を保持。
- **シンプルな SwiftUI インターフェース：** 必要な充電情報に集中した、モダンで見やすいデザイン。

---

## 🔬 Data Transparency / 數據透明度 / 数据透明度 / データの透明性

### English

ChargingPower aims to distinguish actual sensor readings from calculated values.

- Voltage and current are obtained from available hardware sensor readings.
- Power is calculated from voltage × current.
- No estimated battery charging power or discharge power is presented as a directly measured value.
- Sensor readings may still vary in accuracy across different devices.

### 繁體中文

ChargingPower 重視實際感測器讀數與計算數值之間的區別。

- 電壓與電流來自裝置可取得的硬體感測器讀數。
- 功率由電壓 × 電流計算得出。
- 不會將估算的電池充電功率或放電功率包裝成直接測量值。
- 不同裝置的感測器讀數仍可能存在準確度差異。

### 简体中文

ChargingPower 重视实际传感器读数与计算数值之间的区别。

- 电压与电流来自设备可获取的硬件传感器读数。
- 功率由电压 × 电流计算得出。
- 不会将估算的电池充电功率或放电功率包装成直接测量值。
- 不同设备的传感器读数仍可能存在准确度差异。

### 日本語

ChargingPower は、実際のセンサー読み取り値と計算値を区別することを重視しています。

- 電圧と電流は、デバイスから取得可能なハードウェアセンサーの読み取り値を使用します。
- 電力は電圧 × 電流によって計算されます。
- 推定されたバッテリー充電電力や放電電力を、直接測定された値として表示しません。
- デバイスによってセンサーの精度に差が生じる場合があります。

---

## 📱 Compatibility / 裝置相容性 / 设备兼容性 / 対応デバイス

### English

ChargingPower is designed for iOS devices with USB-C hardware sensor support. Actual compatibility depends on device hardware and iOS version. Device-specific testing and community reports are welcome.

### 繁體中文

ChargingPower 以具備 USB-C 硬體感測器支援的 iOS 裝置為目標。實際相容性取決於裝置硬體與 iOS 版本。歡迎提供不同裝置的實測結果與相容性回報。

### 简体中文

ChargingPower 面向具备 USB-C 硬件传感器支持的 iOS 设备。实际兼容性取决于设备硬件与 iOS 版本。欢迎提供不同设备的实测结果与兼容性反馈。

### 日本語

ChargingPower は、USB-C ハードウェアセンサーに対応した iOS デバイスを対象としています。実際の互換性はデバイスのハードウェアおよび iOS のバージョンによって異なります。さまざまなデバイスでの検証結果や互換性に関する報告を歓迎します。

---

## 📄 License / 授權條款 / 授权条款 / ライセンス

**English:** This project is open-sourced under the MIT License.

**繁體中文：** 本專案採用 MIT 授權條款開源。

**简体中文：** 本项目采用 MIT 授权条款开源。

**日本語：** 本プロジェクトは MIT ライセンスのもとでオープンソースとして公開されています。
