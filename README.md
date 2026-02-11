# EMUZ80_RP2350A_Zero_PCB
KiCad PCB for EMUZ80 for my Customized RP2350A_Zero/One board

## What is this.

EMUZ80 は有名なアレだが、Raspberry Pi Pico/Pico2 を得て、Z80 を 4MHz 駆動できるようになった。EMUZ80 の2チップ構成のシンプルさに敬意を表して、Z80 と AE_RP2040 の秋月 B 基板サイズの基板を作成した。

EMUZ80 用にさまざまな mezzanine 基板が作成されている。それらを Pico/Pico2 で利用するためには、mezzanine 基板の制御信号の割り当てを変更する必要がある。そのために、基板中央にジャンパ飛ばし用穴列を設けた。

AE-RP2040 基板配置が盛り上がる機運が高まっているが、Waveshare RP2350-Zero 基板が RP2350A で全30ピン取り出せそうなめどが立ったので、基板裏面パッド8個と表面の多色LED(WS2812)からGPIO16を引っ張ってモジュールを試作した。本基板は、その自作モジュールを使った Z80 駆動のためのものである。

既存のmezzanin基板を活用して他のCPUを駆動するためのコントロール信号割り当て変更の仕組みは、EMUZ80_RP2040 基板から引き継いでいる。




