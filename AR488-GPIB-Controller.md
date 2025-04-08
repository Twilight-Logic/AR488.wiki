Welcome to the AR488 GPIB Controller WiKi!


<h3>Documentation</h3>

The AR488 Manual can be found here:
https://github.com/Twilight-Logic/AR488/blob/master/AR488-manual.pdf


<h3>Supported MCU boards:</h3>

- Arduino Uno
- Arduino Nano
- Arduino Micro (circuit board designs by Artag: https://oshpark.com/profiles/artag)
- Arduino Leonardo
- Arduino Mega 2560
- ESP8266 (as a WiFi add-on to non-WiFi MCU boards)
- Logic Green LGT8F328P
- MightyCore ATMega644
- MightyCore ATMega1284
- Raspberry Pi Pico

To be added:
- Pololu A-Star 328PB

FDor ESP32 support have a look at the ESP-488 project by David Douard
See https://github.com/douardda/AR488)


<h3>Wireless Technologies</h3>

- BlueTooth
- WiFi

<h3>Perpheral chips:</h3>

- SN7516x GPIB Bus Transceiver
- MCP23S17




<!DOCTYPE html>
<html>
<head>
	
	<title></title>
	<meta name="generator" content="LibreOffice 7.4.7.2 (Linux)"/>
	<style type="text/css">
		@page { size: 21cm 29.7cm; margin: 2cm }
		h3 { color: #00000a; text-align: left; orphans: 2; widows: 2; margin-top: 0.25cm; margin-bottom: 0.21cm; direction: ltr; background: transparent; page-break-after: avoid }
		h3.western { font-family: "Liberation Sans", serif; font-size: 14pt; so-language: en-GB; font-weight: bold }
		h3.cjk { font-family: "WenQuanYi Micro Hei"; font-size: 14pt; so-language: zh-CN; font-weight: bold }
		h3.ctl { font-family: "Lohit Devanagari"; font-size: 14pt; so-language: hi-IN; font-weight: bold }
		h2 { color: #00000a; text-align: left; orphans: 2; widows: 2; margin-top: 0.35cm; margin-bottom: 0.21cm; direction: ltr; background: transparent; page-break-after: avoid }
		h2.western { font-family: "Liberation Sans", serif; font-size: 16pt; so-language: en-GB; font-weight: bold }
		h2.cjk { font-family: "WenQuanYi Micro Hei"; font-size: 16pt; so-language: zh-CN; font-weight: bold }
		h2.ctl { font-family: "Lohit Devanagari"; font-size: 16pt; so-language: hi-IN; font-weight: bold }
		h1 { color: #00000a; text-align: left; orphans: 2; widows: 2; margin-bottom: 0.21cm; direction: ltr; background: transparent; page-break-after: avoid }
		h1.western { font-family: "Liberation Sans", serif; font-size: 18pt; so-language: en-GB; font-weight: bold }
		h1.cjk { font-family: "WenQuanYi Micro Hei"; font-size: 18pt; so-language: zh-CN; font-weight: bold }
		h1.ctl { font-family: "Lohit Devanagari"; font-size: 18pt; so-language: hi-IN; font-weight: bold }
		td p { color: #00000a; text-align: left; orphans: 2; widows: 2; margin-bottom: 0cm; direction: ltr; background: transparent }
		td p.western { font-family: "Liberation Serif", serif; font-size: 12pt; so-language: en-GB }
		td p.cjk { font-family: "WenQuanYi Micro Hei"; font-size: 12pt; so-language: zh-CN }
		td p.ctl { font-family: "Lohit Devanagari"; font-size: 12pt; so-language: hi-IN }
		p { color: #00000a; line-height: 115%; text-align: left; orphans: 2; widows: 2; margin-bottom: 0.25cm; direction: ltr; background: transparent }
		p.western { font-family: "Liberation Serif", serif; font-size: 12pt; so-language: en-GB }
		p.cjk { font-family: "WenQuanYi Micro Hei"; font-size: 12pt; so-language: zh-CN }
		p.ctl { font-family: "Lohit Devanagari"; font-size: 12pt; so-language: hi-IN }
		a:visited { color: #800000; text-decoration: underline }
		a:link { color: #0000ff; text-decoration: underline }
	</style>
</head>
<body lang="en-GB" text="#00000a" link="#0000ff" vlink="#800000" dir="ltr"><p class="western" align="center" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<div id="Table of Contents1" dir="ltr">
	<div id="Table of Contents1_Head" dir="ltr"><p style="line-height: 100%; margin-top: 0.42cm; margin-bottom: 0.21cm; page-break-after: avoid">
		<font face="Liberation Sans, serif"><font size="4" style="font-size: 16pt"><b>Table
		of Contents</b></font></font></p>
	</div>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc14980_900281167">The
	AR488 GPIB Controller	5</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc14982_900281167">Introduction	5</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc14991_900281167">Driver Installation	6</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc14993_900281167">Firmware Upgrades	6</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc14995_900281167">Wireless Operation	7</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc14997_900281167">Bluetooth	7</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc14999_900281167">WiFi	7</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15001_900281167">Client Software	7</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15029_900281167">Applications	8</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15031_900281167">GPIB	8</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15033_900281167">A
	Brief Overview	8</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15035_900281167">GPIB
	Addressing	9</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15037_900281167">Operating Modes	9</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15039_900281167">Controller
	Mode	9</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15041_900281167">Device
	Mode	10</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15043_900281167">Transmission of
	Commands and Data	10</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15045_900281167">Sending
	Data and Special Characters	11</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15047_900281167">Receiving
	Data	11</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15049_900281167">Interrupting
	Transmission of Data	12</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15051_900281167">Listen-only
	(LON), Talk-only (TON) and Promiscuous modes	12</a></p>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc15065_900281167">Configuration	13</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15067_900281167">The Configuration
	File	13</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15069_900281167">Board Selection	13</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15071_900281167">Serial Port
	Configuration	14</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15073_900281167">Hardware
	Serial Ports	14</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15075_900281167">Software
	Serial Library	15</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15077_900281167">Enabling
	Bluetooth Support	16</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15079_900281167">Configuring
	the Debug Serial Port	16</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15081_900281167">Serial Handling in
	Applications and Scripts	18</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15083_900281167">Macro Support	18</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15085_900281167">SN7516x GPIB
	Transceiver Support	21</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15087_900281167">Custom Board Layout
	Section	22</a></p>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc15089_900281167">Building
	an AR488 GPIB Interface	24</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15091_900281167">Overview	24</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15108_900281167">Multiple Arduino
	Interfaces on the Bus	26</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15110_900281167">SN7516x GPIB
	Transceiver Integrated Circuits	26</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15112_900281167">Arduino Brownout
	Detection Setting	27</a></p>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc15114_900281167">USB-to-Serial
	UART ICs and Handshaking	29</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15116_900281167">CH340G Serial UART	30</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15118_900281167">Workaround
	1	31</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15120_900281167">Workaround
	2	31</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15122_900281167">FTDI UART (FT232RL)	31</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15124_900281167">CP2102 UART	31</a></p>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc15126_900281167">AR488
	Bluetooth Support	32</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15128_900281167">The HC05 and HC06
	Modules	32</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15142_900281167">Enabling Bluetooth on
	the AR488	34</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15144_900281167">Power-up and
	Detection	35</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15146_900281167">Pairing the AR488
	Bluetooth Interface	36</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15148_900281167">Windows
	10	36</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15150_900281167">Linux	42</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15152_900281167">Troubleshooting
	Information for Linux	44</a></p>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc15154_900281167">Working
	With Third Party Software	47</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15156_900281167">EZGPIB and the Arduino
	Bootloader	47</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15171_900281167">Solution
	1 - Capacitor	47</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15173_900281167">Solution
	2 – Hacking the EZGPIB Binary	48</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15175_900281167">The KE5FX Toolkit	50</a></p>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc15177_900281167">Command
	Reference	51</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15179_900281167">+addr	51</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15181_900281167">++allspoll	52</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15183_900281167">++auto	53</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15185_900281167">++clr	54</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15192_900281167">++dcl	54</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15194_900281167">++default	55</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15196_900281167">++eoi	56</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15198_900281167">++eor	57</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15200_900281167">++eos	58</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15202_900281167">++eot_enable	58</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15204_900281167">++eot_char	59</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15204_900281167%20Copy%201">++eot_char	60</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15206_900281167%20Copy%201">++flags	61</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15206_900281167">++fndl	62</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15215_900281167">++help	63</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15217_900281167">++id	64</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15219_900281167">++idn	65</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15221_900281167">++ifc	65</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15223_900281167">++llo	66</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15225_900281167">++loc	67</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15227_900281167">++lon	68</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15229_900281167">++macro	69</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15231_900281167">++mode	70</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15233_900281167">++ppoll	71</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15235_900281167">++prom	72</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15237_900281167">++read	73</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15239_900281167">++read_tmo_ms	74</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15241_900281167">++ren	74</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15243_900281167">++repeat	75</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15245_900281167">++rst	76</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15247_900281167">++savecfg	77</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15249_900281167">++send	78</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15251_900281167">++spoll	79</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#1%19++srq%19C%7Ctoxmark">++srq	79</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15253_900281167">++srq	81</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15255_900281167">++srqauto	82</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15257_900281167">++status	83</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15259_900281167">++tct	84</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15261_900281167">++ton	85</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15263_900281167">++trg	86</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15265_900281167">++ver	86</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15267_900281167">++verbose	87</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15269_900281167">++xdiag	88</a></p>
	<p style="line-height: 100%; margin-bottom: 0cm"><a href="#__RefHeading___Toc15281_900281167">Appendices	90</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15283_900281167">A – ATMega328P
	Boards	91</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15275_900281167">Connection
	details for UNO and Nano	91</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15277_900281167">Wiring
	diagram	92</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15311_900281167">B - ATMega2560
	boards	94</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15289_900281167">Connection
	details for layout AR488_MEGA2560_D	94</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15329_900281167">Connection
	details for layout AR488_MEGA2560_E1	96</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15331_900281167">Connection
	details for layout AR488_MEGA2560_E2	97</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15291_900281167">Wiring
	Diagram for layout - AR488_MEGA2560_D	98</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15293_900281167">Wiring
	Diagram - layout E1 and E2	99</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15295_900281167">E1/E2
	layout end header pinout details	100</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15297_900281167">C – ATMega32u4
	Boards	101</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15299_900281167">Connection
	details for the Arduino Micro	101</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15301_900281167">Connection
	details for the Leonardo R3	103</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15354_900281167">D – Raspberry
	RP2040/RP2350 Boards	104</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15362_900281167">Connection
	details for Raspberry Pico/W layout RAS_PICO_L1	104</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15364_900281167">Connection
	details for Raspberry Pico/W layout RAS_PICO_L2	106</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15378_900281167">E – Espressif ESP32
	Boards	108</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15380_900281167">Connection
	details for layout ESP32_DEVKIT1_WROOM_32	108</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15382_900281167">Connection
	details for layout ESP32_TTGO_T8_161	109</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15384_900281167">Connection
	details for layout ESP32_LOLIN32_161	110</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15386_900281167">Connection
	details for layout ESP32_ESP32DEV	111</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15388_900281167">F – MightyCore
	ATMega644/1284 Boards	112</a></p>
	<p style="line-height: 100%; margin-left: 1cm; margin-bottom: 0cm"><a href="#__RefHeading___Toc15390_900281167">Connection
	Details for layout AR488_MEGA644P_MCGRAW	112</a></p>
	<p style="line-height: 100%; margin-left: 0.5cm; margin-bottom: 0cm">
	<a href="#__RefHeading___Toc15303_900281167">G - IEEE Connector
	Pinout	113</a></p>
</div>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h1 class="western" style="page-break-before: always"><a name="__RefHeading___Toc14980_900281167"></a><a name="2%252525252525252519The_AR488_GPIB_Contr"></a>
The AR488 GPIB Controller</h1>
<h2 class="western"></h2>
<h2 class="western"><a name="__RefHeading___Toc14982_900281167"></a>Introduction</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif">The
AR488 GPIB controller is an Arduino-based controller for interfacing
with IEEE488 GPIB devices. The code has been tested on Arduino Uno
and Nano 328p boards, the Mega 2560 board, Micro and Leonardo 32U4
boards and MicroCore ATMega644 and ATMega1024 boards. It provides a
low cost alternative to other commercial interfaces. There is also a
forked version for the ESP32 which can be found here:</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">https://github.com/douardda/AR488/tree/esp32</span></font></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif">A
list of other related projects and utilities built by others can be
found here:</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><a href="https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg2184323/#msg2184323"><font face="Calibri, serif"><span lang="en-GB">https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg2184323/#msg2184323</span></font></a></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">To
build an interface, at least one of the aforementioned Arduino boards
will be required to act as the interface hardware. Connecting to an
instrument will require a 16 core cable and a suitable IEEE488
connector. This can be salvaged from an old GPIB cable or purchased
from electronics parts suppliers. Alternatively, a PCB board can be
designed to incorporate a directly mounted  IEEE488 connector.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
project can be expanded by optionally adding </span></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">the</span></font></font></font><font face="Calibri, serif"><span lang="en-GB">
SN75160 and SN75161 GPIB transceiver integrated circuits. These
devices provide proper tri-state IO and buffering between the Arduino
and the GPIB bus. Details of construction as well as mapping of the
Arduino pins to GPIB control signals and the data bus are explained
in the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>Building
an AR488 GPIB Interface</i></span></font><font face="Calibri, serif"><span lang="en-GB">
section.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
interface firmware supports standard Prologix commands (with the
exception of ++help) and adheres closely to the Prologix syntax, but
there are some minor differences. In particular, due to issues with
the longevity of the Arduino EEPROM memory, the ++savecfg command has
been implemented differently. A number of additional custom commands
have also been implemented. Details of all commands can be found in
the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>Command
Reference</i></span></font><font face="Calibri, serif"><span lang="en-GB">
section.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif">The
Table of Contents section of this document is hyperlinked. Use Ctrl +
Right-Click on the mouse to go directly to the relevant section of
the document.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"></h2>
<h2 class="western" style="page-break-before: always"><a name="__RefHeading___Toc14991_900281167"></a>
Driver Installation</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">In
order to be able to connect to a computer via USB, the above
mentioned boards will usually have an on-board serial to USB
converter chip. Windows 7, Windows 10 and Windows 11 will
automatically recognize the 16u2 chip used on genuine Arduino boards
as well as the CHG340G chips used on alternative boards. It will also
recognize the FT232RL adapter board as well as the CP2102 aused on
the ESP32. Windows should automatically install the appropriate
driver from Windows Update and then present a COM port.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
official source for FTDI drivers is here:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><a href="https://www.ftdichip.com/FTDrivers.htm"><font face="Calibri, serif"><span lang="en-GB">https://www.ftdichip.com/FTDrivers.htm</span></font></a></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
VCP driver provides a virtual COM port for communication while the
D2XX (direct) driver allows direct access via a DLL interface.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
official CH340G driver source is here:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><a href="http://www.wch.cn/download/CH341SER_EXE.html"><font face="Calibri, serif"><span lang="en-GB">http://www.wch.cn/download/CH341SER_EXE.html</span></font></a></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
official CVP2102 driver can be found here:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads</span></font></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">There
seems to be no official driver source for the 16u2 chip.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Modern
versions of Linux such as Mint, MX and Ubuntu contain these driver
modules in the kernel and so will automatically recognize both
chipsets.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">There
is also an interesting alternative Nano board made by Logic Green.
This has an LGT8F328P (328p) clone MCU capable of twice the speed of
the Nano. The UART is a Holtek HT42B534-2 IC. This UART chip does not
appear to be officially supported in Linux seem to be recognized by
the Kernel. There seems to be no official driver source for the
Holtek chip but it should be recognized by Windows.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc14993_900281167"></a>Firmware
Upgrades</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif">The
firmware is updated by compiling the source in the Arduino IDE and
then uploading the compiled code over USB, but an AVR programmer can
also be used to upload the compiled firmware binary to the Arduino
microcontroller.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Updates
are available from </span></font><font color="#0000ff"><u><a href="https://github.com/Twilight-Logic/AR488"><font face="Calibri, serif"><span lang="en-GB">https://github.com/Twilight-Logic/AR488</span></font></a></u></font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h2 class="western" style="page-break-before: always"><a name="__RefHeading___Toc14995_900281167"></a>
Wireless Operation</h2>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc14997_900281167"></a>Bluetooth</h3>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><span lang="en-GB">The AR488 interface
can communicate using a Bluetooth HC05 master module. The HC05 module
supports command mode and can be auto-configured by the AR488 sketch
using serial communication. Details of how to enable and configure
this feature can be found in the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>Configuration</i></span></font><font face="Calibri, serif"><span lang="en-GB">
and </span></font><font face="Calibri, serif"><span lang="en-GB"><i>Bluetooth</i></span></font><font face="Calibri, serif"><span lang="en-GB">
sections. While it is possible to use the HC06 slave module to
provide Bluetooth communication, the slave module does not support
command mode so cannot be configured remotely by the AR488 sketch. It
has to be configured manually. For this reason, the master module is
recommended.</span></font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc14999_900281167"></a>WiFi</h3>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><span lang="en-GB">David Douard has
produced fork of the AR488 project running on an ESP32. His project
can be found here:</span></font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">https://github.com/douardda/AR488-ESP32/tree/esp32</span></font></u></font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15001_900281167"></a>Client
Software</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
interface can be accessed via a number of software client programs.</span></font></p>
<p class="western" style="line-height: 100%; margin-left: 1.27cm; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Serial
Terminal software:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">https://www.putty.org/</span></font></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">EZGPIB:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">http://www.ulrich-bangert.de/html/downloads.html</span></font></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">KE5FX
GPIB Toolkit (GPIB Configurator):</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><a href="http://www.ke5fx.com/gpib/readme.htm"><font face="Calibri, serif"><span lang="en-GB">http://www.ke5fx.com/gpib/readme.htm</span></font></a></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Python
scripts and almost anything that can access the Prologix adapter</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Terminal
clients connect via a virtual COM port and should be set to 115200
baud, no parity, 8 data bits and 1 stop bit when connecting to the
interface. On Linux, the port will be a TTY device such as
</span></font><font face="Calibri, serif"><span lang="en-GB"><i>/dev/ttyUSB0</i></span></font><font face="Calibri, serif"><span lang="en-GB">
or </span></font><font face="Calibri, serif"><span lang="en-GB"><i>/dev/ttyACM0</i></span></font><font face="Calibri, serif"><span lang="en-GB">.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Specific
considerations may apply when using an Arduino based interface with
EZGPIB and the KE5FX toolkit. These are described in the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>Working
with EZGPIB and KE5FX </i></span></font><font face="Calibri, serif"><span lang="en-GB">section.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15029_900281167"></a>
Applications</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">There
are a number of compatible applications that can be used with the
AR488:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Luke
Mester’s Instrument Control Software (HP3478 and WaveTek 178) :</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><a href="https://mesterhome.com/gpibsw/hp3478a/"><font face="Calibri, serif"><span lang="en-GB">https://mesterhome.com/gpibsw/</span></font></a></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Data
logging software by Nirav Patel:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><a href="https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg3586488/#msg3586488"><font face="Calibri, serif"><span lang="en-GB">https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg3586488/#msg3586488</span></font></a></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">PyMeasure:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><a href="https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg4604662/#msg4604662"><font face="Calibri, serif"><span lang="en-GB">https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg4604662/#msg4604662</span></font></a></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">https://pymeasure.readthedocs.io/en/latest/</span></font></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15031_900281167"></a>GPIB</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15033_900281167"></a>A
Brief Overview</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">GPIB
is an early technology designed for interconnecting  computers,
peripherals (displays, disks and printers) and instruments originally
designed by HP and known as the Hewlett-Packard Interface Bus (HPIB).
This was later published by the Institute of Electrical and
Electronics Engineers as document IEEE488/1975. It became adopted by
other companies and became known as the General Purpose Interface Bus
(GPIB). The standard has been updated and released as IEEE488.1 and
later IEEE488.2.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">The
GPIB bus is a parralel bus consisting of 8 data signals to transmit
characters plus 8 control signals. It uses relatively heavy 24 way
cables terminated with a 24-way Centronics connector. Modern
implementations can run over Ethernet cables. </font></font>
</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">There
have been further enhancements to the Standards for Programmable
Instrumentation (SCPI) and National Instruments “high speed 488”.
Some interesting historical and technical information can be found
here:</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font size="3" style="font-size: 12pt"><a href="https://www.hp9845.net/9845/tutorials/hpib/"><font face="Calibri, serif"><span lang="en-GB">https://www.hp9845.net/9845/tutorials/hpib/</span></font></a></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">Full
details of the standard can be found here:</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font size="3" style="font-size: 12pt"><a href="https://webuser.unicas.it/misure/MAQ_OLD%20(VO)/Dispense/DISP_7STANDARD%20IEEE%20488_2%201992.pdf"><font face="Calibri, serif"><span lang="en-GB">https://webuser.unicas.it/misure/MAQ_OLD%20(VO)/Dispense/DISP_7STANDARD%20IEEE%20488_2%201992.pdf</span></font></a></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h3 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15035_900281167"></a>
GPIB Addressing</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">In
order to identify addresses on the bus, each device has to have a
GPIB address. GPIB addresses range from 0 to 31, there being 32
available addresses in all. Address 0 is often used by the
controller. These are known as primary addresses.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">In
addition to primary addresses, there is also an expanded addressing
scheme known as secondary addressing. This add a second address byte
to the primary address. Addresses range from 0 to 31 as for primary
addressing but the combination of two address bytes allows a larger
number of devices to be addressed.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">In
order to remote-control an instrument, the controller may send
control bytes which also all have values below 32. So how does the
instrument it differentiate these values?</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">When
GPIB sends an address over the bus, the value of the byte that it
actually sends will depend on whether its a primary address or
secondary address. The GPIB bus is not a duplex bus, in other words
characters can only be sent in one direction at a time. Therefore,
the controller addresses an instrument to either listen or to talk.
This is also done by changing the value of the primary address. To
address a device to listen, the controller will add 32 (0x20) to the
primary address value. To address a device to talk, the controller
will add 64 (0x40) to the address value. What this is actually doing
is setting bits 5 and 6 of the address byte. When the controller
wants to send a secondary address, it adds 96 (0x60) to the address
which sets both bits.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">In
this way the instrument can determine whether it has been addressed
to listen, talk or has received a secondary address. This is also why
you might see secondary addresses referenced as values between 0-31
or between 96-126. If neither bit is set, then the value is actually
below 32 and the instrument interprets this as a control byte.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font size="3" style="font-size: 12pt"><font face="Calibri, serif"><span lang="en-GB">The
AR488 supports both primary and secondary addressing using the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++addr</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command. It also provides two additional commands (</span></font><font face="Calibri, serif"><span lang="en-GB"><i>++secread</i></span></font><font face="Calibri, serif"><span lang="en-GB">
and </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++secsend</i></span></font><font face="Calibri, serif"><span lang="en-GB">)
to simplify sending and receiving data when using a secondary
address.</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15037_900281167"></a>Operating
Modes</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
interface can operate in both controller and device modes.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15039_900281167"></a>Controller
Mode</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">In
this mode the interface can control and read data from various
instruments including Digital multimeters (DMMs). oscilloscopes,
signal generators and spectrum analyzers. When powered on, the
controller and sends out an IFC (Interface Clear) to the GPIB bus to
indicate that it is now the Controller-in-Charge (CIC).</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">All
commands are preceded with the ++ sequence and terminated with a
carriage return (CR), newline [a.k.a. linefeed] (LF) or both (CRLF).
Commands are sent to or affect the currently addressed instrument
which can be specified with the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++addr</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command (see command help for more information).</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">By
default, the controller is at GPIB address 0.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">As
with the Prologix interface, the controller has an auto mode that
allows data to be read from the instrument without having to
repeatedly issue </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++read</i></span></font><font face="Calibri, serif"><span lang="en-GB">
commands. After </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++auto
1</i></span></font><font face="Calibri, serif"><span lang="en-GB"> is
issued, the controller will continue to perform reading of
measurements automatically after the next </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++read</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command is used and using the parameters that were specified when
issuing that command.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15041_900281167"></a>Device
Mode</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
interface supports device mode allowing it to be used to send data to
GPIB devices such as plotters via a serial USB connection. All device
mode commands are supported.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15043_900281167"></a>Transmission
of Commands and Data</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">All
data from the computer is sent to the interface over the USB to
Serial. C</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">ommands
</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">sent
to the interface </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">are
prefixed with a double plus sign ++ . </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">Anything
sent with this prefix is processed by the command parser. </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">Data
</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">to
be sent directly to the instrument is not </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">prefix</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">ed</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">and</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">is</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
sent directly </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">over
GPIB </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">to
the instrument. </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">Character
sequences are</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
terminated with a line ending character, </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">which
is </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">usually
CR, LF or CRLF depending on the operating system in use and the
terminal software settings. The terminators are stripped </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">by
the interface </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">before
the data </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">is
processed</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">.
A terminator corresponding to the configuration of the AR488
interface (</span></span></font><font face="Calibri, serif"><span lang="en-GB"><i>see
++eos and ++eoi</i></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
commands) is then appended before onward transmission over GPIB to
the instrument.</span></span></font></p>
<p class="western" style="font-style: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">Data
returned from the instrument is not processed or parsed with one
exception. If EOI </span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">only
</span></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">is
being used as a terminator, a character may be substituted to
indicate a terminator depending on the configuration of the </span></span></font><font face="Calibri, serif"><span lang="en-GB"><i>++eot</i></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
and </span></span></font><font face="Calibri, serif"><span lang="en-GB"><i>++eot_char</i></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
commands.</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15045_900281167"></a>
Sending Data and Special Characters</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Carriage
return (CR,  hex 0D, decimal 13), newline [a.k.a linefeed] (LF, hex
0A, decimal 10), escape (hex 1B, decimal 27) and ‘+’ (hex 2B,
decimal 43) are special “control” characters. Carriage return and
newline terminate command strings and direct instrument commands,
whereas the sequence ‘++’ precedes a command token. Special care
needs to be taken when sending binary data to an instrument, because
we do not want control characters to be interpreted as some kind of
action. Rather, they need to be treated as ordinary binary data and
transmitted as part of the binary data stream.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">When
sending binary data, the above mentioned characters must be ‘escaped’
by preceding them with a single escape (hex 1B, decimal 27) byte. For
example, consider sending the following binary data sequence:</span></font></p>
<p class="western" align="center" style="line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><span lang="en-GB">54 45 1B 53 2B 0D 54
46</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">It
would be necessary to escape the 3 control characters and send the
following:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" align="center" style="line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><span lang="en-GB">54 45 </span></font><font face="Calibri, serif"><span lang="en-GB"><b>1B</b></span></font><font face="Calibri, serif"><span lang="en-GB">
1B 53 </span></font><font face="Calibri, serif"><span lang="en-GB"><b>1B</b></span></font><font face="Calibri, serif"><span lang="en-GB">
2B </span></font><font face="Calibri, serif"><span lang="en-GB"><b>1B</b></span></font><font face="Calibri, serif"><span lang="en-GB">
0D 54 46</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Without
these additional escape character bytes, the special control
characters present in the sequence will be interpreted as actions and
an incomplete or incorrect data sequence will be sent.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">It
will also likely be necessary to prevent the interface from
terminating the binary data sequence with the usual carriage return,
newline or both (0D 0A) as this will confuse most instruments and
rely on the EOI signal instead. The command </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++eos
3</i></span></font><font face="Calibri, serif"><span lang="en-GB">
can be used to turn off the transmission of termination characters.
The command </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++eos
0</i></span></font><font face="Calibri, serif"><span lang="en-GB">
will restore default operation. See the command help that follows for
more details.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15047_900281167"></a>Receiving
Data</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Binary
data received from an instrument is transmitted over GPIB and then
via serial over USB to the host computer PC unmodified. Since binary
data from instruments is not usually terminated by CR or LF
characters (as is usual with ASCII data), the EOI signal can be used
to indicate the end of the data transmission. Detection of the EOI
signal while reading data can be accomplished with the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++read
eoi</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command, while an optional character can be added as a delimiter with
the</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">+</span></font><font face="Calibri, serif"><span lang="en-GB"><i>+eot_enable</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command (see the command help that follows). The instrument must be
configured to send the EOI signal. For further information on
enabling the sending of EOI see your instrument manual.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15049_900281167"></a>
Interrupting Transmission of Data</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">In
normal operation, the user issue the ++ command, the instrument
responds and data is returned form the instrument over serial. Once
the transmission is complete, the next </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command can be sent. However, under certain conditions when the
instrument is addressed to talk, data transmission may continue
indefinitely, for example:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<ul>
	<li><p class="western" style="line-height: 100%; margin-bottom: 0cm">
	<font face="Calibri, serif"><span lang="en-GB">when </span></font><font face="Calibri, serif"><span lang="en-GB"><i>eos</i></span></font><font face="Calibri, serif"><span lang="en-GB">
	is set to 3 [no terminator character] and the expected termination
	character is not received from the instrument</span></font></p>
	<li><p class="western" style="line-height: 100%; margin-bottom: 0cm">
	‘<font face="Calibri, serif"><span lang="en-GB">read with eoi’
	has been configured on the interface but the instrument is not
	configured to assert eoi</span></font></p>
	<li><p class="western" style="line-height: 100%; margin-bottom: 0cm">
	<font face="Calibri, serif"><span lang="en-GB">auto mode is enabled</span></font></p>
</ul>
<p class="western" style="line-height: 100%; margin-left: 1.27cm; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">If
this happens, the interface should still respond to the a double plus
followed by an exclamation mark </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++!</i></span></font><font face="Calibri, serif"><span lang="en-GB">
or a command (e.g. ++auto 0 or ++rst). There may be a slight delay
before response but data transmission should stop allowing the
interface or instrument configuration to be adjusted.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15051_900281167"></a>Listen-only
(LON), Talk-only (TON) and Promiscuous modes</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">In
device mode, the interface supports “listen-only”, “talk-only”
and promiscuous modes (for further details see the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++lon,
++ton</i></span></font><font face="Calibri, serif"><span lang="en-GB">
and </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++prom</i></span></font><font face="Calibri, serif"><span lang="en-GB">
commands. Talk-only and listen-only modes are non-addressed modes and
do not require a GPIB address to be set. Any GPIB address that has
already been set is ignored. </span></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">In</span></font></font></font><font face="Calibri, serif"><span lang="en-GB">
either of these modes, devices are not controlled by the CIC. Data
characters are sent using standard GPIB handshaking , but GPIB
commands are ignored. The bus acts as a simple one way transmission
medium. In </span></font><font face="Calibri, serif"><span lang="en-GB"><i>LON</i></span></font><font face="Calibri, serif"><span lang="en-GB">
mode, the device is in listen-only mode and will receive any data
placed on the bus by a talker in </span></font><font face="Calibri, serif"><span lang="en-GB"><i>Talk-Only</i></span></font><font face="Calibri, serif"><span lang="en-GB">
Mode. In </span></font><font face="Calibri, serif"><span lang="en-GB"><i>TON</i></span></font><font face="Calibri, serif"><span lang="en-GB">
mode the device is in </span></font><font face="Calibri, serif"><span lang="en-GB"><i>Talk-Only
</i></span></font><font face="Calibri, serif"><span lang="en-GB">mode.
It can send data only and cannot receive data from other devices on
the bus. </span></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">Only
one talker can exist on the bus, but it is possible to have many
listeners</span></font></font></font><font face="Calibri, serif"><span lang="en-GB">.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">In
P</span></font></font></font><font face="Calibri, serif"><span lang="en-GB">romiscuous
mode the interface will ignore addressing and receive any data being
sent across the GPIB bus and can be used when there is a controller
on the bus. It will ignore command bytes and forward only the
received data to the serial port.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif">LON
and TON are standard GPIB modes. Promiscuous mode is a custom option
provided by the AR488 interface.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h1 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15065_900281167"></a>
Configuration</h1>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15067_900281167"></a>The
Configuration File</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Configuration
of the AR488 is achieved be editing the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">AR488_Config.h</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
file. This is a C++ style header file containing various definition
statements, also known as ‘define macros’ , starting with keyword
 ‘</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#define’</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">,
that can be used to configure the firmware. The </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">AR488_config.h</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
file must be included in the main AR488 sketch as well as any other
module header file (e.g. </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">AR488_Layouts.cpp</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
and </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">AR488_Layouts.h</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">)
with an include statement:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#include
&quot;AR488_Config.h</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">A
number of these definition statements are contained within an </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#ifdef
.. #endif</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
construct, some of which may contain additional </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#else</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
or </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#elif</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
elements. The presence of these constructs is necessary and they
should not be changed or removed. Only the definitions within them
should be  changed as required. Nothing should need to be changed in
any other file.</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
firmware version is defined at the top of the </span></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">AR488_Config.h</span></font></font><font face="Calibri, serif"><span lang="en-GB">
file in the format:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Courier New, serif"><font size="2" style="font-size: 10pt">#define
FWVER &quot;AR488 GPIB controller, ver. 0.51.09, 20/06/2022&quot;</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#define</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
command is a compiler directive instructing it to store the version
string, whoch is contained within the double quotes, in a variable
called </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">FWVER</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">.
This variable is used to present the version information within the
program. It should not exceed 47 characters in length and ideally
should also not be changed. If required, the string can be overridden
using the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">++id</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
command (see the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Command
Reference</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">).</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15069_900281167"></a>Board
Selection</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
AR488 supports a number of Arduino AVR boards and also a custom GPIO
pin layout which can be defined by the user in the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Custom
Board Layout</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
section. If a custom GPIO pin layout is to be used, then following
entry must have the comment characters (preceding ‘//’) removed:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR488_CUSTOM</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Otherwise,
the comment characters should remain in place which has the effect of
disabling the definition by designating it as a comment. The compiler
ignores comment statements. Following this is an </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#ifdef</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
statement containing several sections preceded by an </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#elif</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
keyword. Each of these is followed by a token that corresponds to
known Arduino definitions for microprocessor types. The structure
looks like this:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm; page-break-before: always">
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">/*</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">*
Configure the appropriate board/layout section</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">*
below as required</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">*/</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#ifdef
AR488_CUSTOM</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">…</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#elif
__AVR_Atmega328P__</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">…</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#elif
__AVR_Atmega32U4__</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">...</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#elif
__AVR_Atmega2560__</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">…</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#endif
 // Board/layout selection</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">When
the custom layout is selected, all other layouts are ignored. If the
custom layout is not selected, then the section corresponding to the
automatically detected Arduino microprocessor will apply.  Each
section contains a definition referencing one or more pre-defined
board layouts as well as serial port definitions corresponding to the
features of specific boards. For example here are the definitions for
boards based on the 328p microprocessor which are found within the 
</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">__AVR_Atmega328P__</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
section of the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#ifdef</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
statement:</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">/***
UNO and NANO boards ***/</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#elif
__AVR_ATmega328P__</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">/*
Board/layout selection */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
AR488_UNO</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR488_NANO</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
section contains definitions for two boards, namely the Uno and the
Nano. Only ONE of these should be selected by removing the preceding
comment characters:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
AR488_UNO</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR488_NANO</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
default entry is </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">AR488_UNO</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">,
which selects the pre-defined template for the Arduino UNO board in
AR488_Hardware.h. Selecting AR488_NANO will select the pre-defined
template for the Nano board. In order to compile the sketch for the
selected board, in addition to selecting the template in Config.h,
the correct board must be selected in the Board Manager within the
Arduino IDE (see Tools | Board: ).</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><b>It
is important to make sure that the correct board is selected in the
Arduino IDE Boards Manager (</b></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><b>Tools
=&gt; Board</b></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><b>)
otherwise the sketch will not compile correctly.</b></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15071_900281167"></a>Serial
Port Configuration</h2>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15073_900281167"></a>Hardware
Serial Ports</h3>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
firmware implements separate ports for data flow and debug messages.
These can be enabled activating or de-activating the DATAPORT_ENABLE</span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">and
DEBUG_ENABLE flags by adding or removing the preceding comment ‘//’
character sequence. In order to receive data from instruments and
responses to commands, DATAPORT_ENABLE must be defined, otherwise the
port will be disabled and there will be no output. It is not
recommended to comment this flag out.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Here
is an example of the serial port configuration section for the data
port:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">/*****
Communication port *****/</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DATAPORT_ENABLE</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#ifdef
DATAPORT_ENABLE</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
Serial port device</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
AR_SERIAL_PORT Serial</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
#define AR_SERIAL_SWPORT</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
Set port operating speed</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
AR_SERIAL_SPEED 115200</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
Enable Bluetooth (HC05) module?</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR_SERIAL_BT_ENABLE 12        // HC05 enable pin</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR_SERIAL_BT_NAME &quot;AR488-BT&quot;  // Bluetooth device name</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR_SERIAL_BT_CODE &quot;488488&quot;    // Bluetooth pairing code</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#endif</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">AR_SERIAL_PORT
specifies the port name to use.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">AR_SERIAL_SPEED
specifies the baud rate to use.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">On
most interfaces the primary serial interface is called </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">,
however interfaces come in various flavours. Boards such as the UNO,
Nano and Mega2560 implement a hardware UART chip. The primary port on
boards that are based on the 32u4 microcontroller, such as Micro Pro
and Leonardo, is implemented in firmware and called a CDC port. In
addition, these boards have a hardware port called </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial1</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
implemented on the Rx/Tx pins.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
Mega 2560 has 4 hardware serial ports so either of ‘</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial’</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">,
‘</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial1’</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">,
‘</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial2’</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
or ‘</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial3’
</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">should
</span></span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">be
selected. Most likely the default port named </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
will be used although other options are possible if required.
However, please note that the default GPIO pin layout for the Mega
2560 board (AR488_MEGA2560_D) uses the pins assigned to </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Serial2
</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">for
other purposes, so this cannot be used as a serial port when that
particular layout definition is in use. However, it can be used with
the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">E1</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
and </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">E2</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
definitions.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Since
the format for serial port names is standard for both hardware and
CDC ports, the Arduino handles this automatically behind the scenes.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15075_900281167"></a>Software
Serial Library</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">A
serial port can also be implemented using a library called
</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
which allows a pair of arbitrary GPIO pins to be used to run a serial
port. </span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">T</span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">he
AR488 supports this option, although ports implemented using this
library have a practical speed limitation of 57600 baud. Ports
implemented using the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
library need additional configuration options to be specified.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">To
define a SoftwareSerial port, the entry:</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
AR_SERIAL_PORT Serial</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Needs
to be commented out. Instead the line:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
#define AR_SERIAL_SWPORT</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Needs
to be uncommented by removing the preceding ‘//‘.</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
port section then needs to be configured by specifying the RX and TX
pins as shown in the example below:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#if
defined(AR_SERIAL_TYPE_SW) || defined(DB_SERIAL_TYPE_SW)</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
SW_SERIAL_RX_PIN 11</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
SW_SERIAL_TX_PIN 12</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#endif</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">It
should be noted only ONE </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
port can be set per board, and only ONE serial port can be enabled in
within the data port section.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15077_900281167"></a>Enabling
Bluetooth Support</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
AR488 firmware supports Bluetooth using the HC05 module. Since
communication between the Arduino and the HC05 module is via serial,
</span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">i</span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">t
is important that a serial port is configured as indicated above
first.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">Once
that is done, Bluetooth can be enabled by un-commenting and
configuring the following 3 lines:</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR_SERIAL_BT_ENABLE 12        // HC05 enable pin</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR_SERIAL_BT_NAME &quot;AR488-BT&quot;  // Bluetooth device name</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
AR_SERIAL_BT_CODE &quot;488488&quot;    // Bluetooth pairing code</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">AR_SERIAL_BT_ENABLE
sets the GPIO pin that is connected to the EN(able) pin on the HC05.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">AR_SERIAL_BT_NAME
sets the device name that is broadcast by the HC05.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt">AR_SERIAL_BT_CODE
sets the Bluetooth pairing code.</font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">More
detailed information on pairing and setting up in Windows and Linux
can be found in the Bluetooth section.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15079_900281167"></a>Configuring
the Debug Serial Port</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
Debug port is configured in a similar way to the data port. It can be
set to the same port as the data port, or to a separate one, allowing
debug messages to be sent to a separate interface. Here is an example
of the configuration:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_ENABLE</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#ifdef
DEBUG_ENABLE</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
Serial port device</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
#define DB_SERIAL_PORT Serial</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DB_SERIAL_SWPORT</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
Set port operating speed</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DB_SERIAL_SPEED </span></span></font></font><font color="#00000a"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">57600</span></span></font></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font color="#00000a"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#endif</span></span></font></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">DEBUG_ENABLE
enabled or disables the debug port.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">DB_SERIAL_PORT
sets the port name. </span></span></font></font>
</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">DB_SERIAL_SWPORT
alternatively sets a </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
port. The Tx and Rx pins need to be set in the </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
port configuration section. Only ONE </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
port can be set per board. </span></span></font></font>
</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">DB_SERIAL_SPEED
sets the baud rate for the port.</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">To
enable this feature, first uncomment </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">#define
DEBUG_ENABLE. </span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">Set
the serial port to the port that will receive the debug messages and
</span></span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">c</span></span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">onfigure
the baud rate. If using </span></span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">,
comment out DB_SERIAL_PORT and un-comment DB_SERIAL_SWPORT instead.
Next, configure the GPIO pins to be used, for example:</span></span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">#if
defined(AR_SERIAL_SWPORT) || defined(DB_SERIAL_SWPORT)<br/>
  #define
SW_SERIAL_RX_PIN 50</span></span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">#define
SW_SERIAL_TX_PIN 51</span></span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">#endif</span></span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">The
above example will configure a </span></span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">
port at 57600 baud on GPIO pins 50 and 51. Please note that the
maximum advisable speed for a </span></span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">
port is 57600 baud.</span></span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
next step is to select the debug message you require to view.
Selectively enabling debug levels can be helpful when trying to
diagnose a problem. They should not be required or left enabled for
normal running of the interface, but only enabled when required for
debugging. </span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">O</span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">ne
or more of the following can be enabled by removing the preceding </span></span></font></font><font face="Courier New, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">//</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
comment characters:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
Main module</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_SERIAL_INPUT    // serialIn_h(), parseInput_h()</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_CMD_PARSER      // getCmd()</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_SEND_TO_INSTR   // sendToInstrument();</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_SPOLL           // spoll_h()</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_DEVICE_ATN      // attnRequired()</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_IDFUNC          // ID command</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
AR488_GPIBbus module</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_GPIBbus_RECEIVE // GPIBbus::receiveData(), GPIBbus::readByte()</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_GPIBbus_SEND    // GPIBbus::sendData()</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_GPIBbus_CONTROL // GPIBbus::setControls() </span></span></font></font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_GPIB_COMMANDS   // GPIBbus::sendCDC(), GPIBbus::sendLLO(),
GPIBbus::sendLOC(), GPIBbus::sendGTL(), GPIBbus::sendMSA() </span></span></font></font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_GPIB_ADDRESSING // GPIBbus::sendMA(), GPIBbus::sendMLA(),
GPIBbus::sendUNT(), GPIBbus::sendUNL() </span></span></font></font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_GPIB_DEVICE     // GPIBbus::unAddressDevice(),
GPIBbus::addressDevice</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
GPIB layout module</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_LAYOUTS</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
EEPROM module</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_EEPROM          // EEPROM</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">  <font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
AR488 Bluetooth module</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
DEBUG_BLUETOOTH       // bluetooth</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Provided
that ENABLE_DEBUG has been set and one of the above options has been
selected, debug messages will be sent to the configured debug serial
port. This can be the same port as the data port or, </span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">w</span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">here
the board provides additional serial ports or where sufficient GPIO
pins are available to use </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">SoftwareSerial</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">,
this can be an alternative serial port. The advantage of sending
debug messages to another port is that </span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">they</span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
will not interfere with normal interface communications. </span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">D</span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">ebug
messages can be viewed on the alternative ‘debug’ port while
normal interface operations are in progress on the communications
port. </span></span></font></font>
</p>
<p class="western" style="font-style: normal; font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">Debug
messages do not include messages shown when verbose mode is enabled
with the</span></span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">++verbose</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">
command. When the interface is being directly controlled by another
program, verbose mode should be turned off otherwise verbose messages
may interfere with normal operations.</span></span></span></font></font></p>
<p class="western" style="font-style: normal; font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-style: normal; font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15081_900281167"></a>Serial
Handling in Applications and Scripts</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">When
working with programs and scripts (e.g. Python), it should be bourne
in mind that the Arduino is only 64 bytes in size. Due to the memory
constraints of the Arduino, the additional processing buffer provided
by the AR488 program is also limited to only 128 bytes. The UART ICs
on some boards </span></span></font></font><font color="#00000a"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">provide</span></span></font></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
no handshaking between the PC and the Arduino serial port. Although
the Arduino can keep up pretty well, the serial input buffer can
easily overflow with loss of characters if too much data is passed
too quickly. This means that a bit of trial and error may be required
when working with scripts to establish whether and how much delay is
required between commands. A short delay may sometimes be needed to
avoid a buffer overflow. The amount of delay will depend on factors
such as the interface hardware being used, the time taken for the
instrument to respond, as well as the GPIB speed of the instrument
being addressed.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15083_900281167"></a>Macro
Support</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Macros
in this context are short sequences of commands that can be used to
accomplish a particular task. </span></font><font face="Calibri, serif"><span lang="en-GB">Controlling
an instrument usually requires sequences of commands to be sent to
the device to configure it, or to perform a particular task.
Sometimes such sequences are performed frequently or repetitively. In
those circumstances, it may be more efficient to pre-program the
required sequence and then execute it when required using a single
command.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
AR488 supports a macro feature which allows user programmed command
sequences to be run when the interface starts up, as well as up to 9
user defined command sequences to be executed at runtime.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Macros
must be programmed before the sketch is compiled and uploaded to the
interface. Macros can be added to the designated </span></font><font face="Calibri, serif"><span lang="en-GB"><i>AR488
MACROS SECTION</i></span></font><font face="Calibri, serif"><span lang="en-GB">
in the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>AR488_Config.h</i></span></font><font face="Calibri, serif"><span lang="en-GB">
file. Both interface ++ commands and direct instrument commands can
be included in macros. Programming specific instruments is beyond the
scope of this manual as commands will be specific to each instrument
or implemented according to the manufacturers choice of programming
language or protocol. However, in general, in order to create macros,
a few simple rules will need to be followed.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Firstly,
macros need to be enabled. In the AR488_Config.h file there are two
definitions under the heading ‘Enable Macros’:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#define
USE_MACROS    // Enable the macro feature</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#define
RUN_STARTUP   // Run MACRO_0 (the startup macro)</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
</span></font><font face="Calibri, serif"><span lang="en-GB"><i>#define
USE_MACROS</i></span></font><font face="Calibri, serif"><span lang="en-GB">
construct enables or disables the macro feature. When this line is
commented out by preceding it with ‘//’ then macros are disabled.
Removing the preceding ‘//’ will enable the macro feature.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
</span></font><font face="Calibri, serif"><span lang="en-GB"><i>#define
RUN_STARTUP</i></span></font><font face="Calibri, serif"><span lang="en-GB">
statement controls whether the start-up macro will run when the
interface is powered up or re-started. The start-up macro is
designated MACRO_0 and if </span></font><font face="Calibri, serif"><span lang="en-GB"><i>#define
RUN_STARTUP</i></span></font><font face="Calibri, serif"><span lang="en-GB">
is enabled, this macro will run when the interface is powered on or
reset.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">When
</span></font><font face="Calibri, serif"><span lang="en-GB"><i>#define
USE_MACROS </i></span></font><font face="Calibri, serif"><span lang="en-GB">is
disabled, then the start-up macro will not be activated when the
interface is powered up or reset and none of the user macros (1-9)
will be available at runtime. </span></font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">When
enabled, MACRO_0 will run when the interface is powered up or reset
but only if </span></font><font face="Calibri, serif"><span lang="en-GB"><i>#define
RUN_STARTUP</i></span></font><font face="Calibri, serif"><span lang="en-GB">
is also enabled. The user macros (1-9) will always be available and
can be executed by the user at runtime by using the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++macro</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command. For more information please see the         </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++macro</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command heading in the Command Reference.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
start-up macro can be used in addition to the interface settings that
can be saved using the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++savecfg</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command, to not only to set up the interface, but also to initialise
and configure the instrument for a specific function. In this way,
instrument commands that select function, range and other control
features can be sent automatically as the interface starts up.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Unless
steps have been taken to disable the automatic reset that occurs when
a USB serial connection is opened to the interface, the start-up
macro will run every time that a serial connection is initiated to
the interface. On the other hand, disabling reset prevents the
Arduino from being programmed via USB, so is not advised unless the
intention is to program the Arduino using a suitable AVR programmer. </span></font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">In
the AR488_Config.h file,  sketch, below the help information there is
a section that starts:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/********************************/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/*****
AR488 MACROS SECTION *****/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/*****
vvvvvvvvvvvvvvvvvvvv *****/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#ifdef
USE_MACROS</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Macros
are defined here. The first macro is the startup macro, an example of
which might be defined as follows:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#define
MACRO_0 &quot;\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>++addr
9\n\</b></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>++auto
2\n\</b></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>*RST\n\</b></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>:func
'volt:ac'</b></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">&quot;</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/*
End of MACRO_0 (Startup macro)*/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Note
that the macro code itself, is shown in </span></font><font face="Calibri, serif"><span lang="en-GB"><b>bold,</b></span></font><font face="Calibri, serif"><span lang="en-GB">
and has been inserted immediately after the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>#define
MACRO_0</i></span></font><font face="Calibri, serif"><span lang="en-GB">
line and before the ending comment:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#define
MACRO_0 “\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><span lang="en-GB"><b>macro</b></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">“</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/*&lt;-End
of startup macro*/</span></font></font><font face="Calibri, serif"><span lang="en-GB">.
</span></font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif">All
macro commands comprising the macro must be placed after the ‘\’
on the first line and before the final quote on the line before the
ending comment. Nothing outside of these lines, including the quote
marks and the ‘\’ and after the macro name should be modified.
The final quote mark can be appended to the last command in the
sequence if preferred. It is shown here on a separate line for
clarity. Everything between the two quote marks is a string of
characters and must be delimited. The ‘\’ character indicate to
the pre-processor that the string continues on the next line. Each
command ends with ‘\n’ which is the newline terminator and serves
to delimit each command. The actual sequence shown above is therefore
comprised of 4 commands, each command ending with ‘\n’ and then a
‘\’ to indicate that the next command is to follow on the next
line. Try to avoid leaving or including any unnecessary spaces.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Each
of these commands is either a standard AR488 interface command found
in the command reference, or an instrument specific command. All
AR488 interface Prologix style commands begin with </span></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">++
</span></font></font><font face="Calibri, serif"><span lang="en-GB">so
the first two commands set the GPIB address to </span></font><font face="Calibri, serif"><span lang="en-GB"><i>7</i></span></font><font face="Calibri, serif"><span lang="en-GB">
and </span></font><font face="Calibri, serif"><span lang="en-GB"><i>auto</i></span></font><font face="Calibri, serif"><span lang="en-GB">
to </span></font><font face="Calibri, serif"><span lang="en-GB"><i>1</i></span></font><font face="Calibri, serif"><span lang="en-GB">.
The next two commands are direct instrument commands using the SCPI
protocol, the first of which resets the instrument and the second
selects the instrument AC voltage function.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">As
shown, each command must be terminated with a ‘\n’ (newline) or
‘\r’ (carriage return) delimiter character.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">User
defined macros that can be run using the </span></font><font face="Calibri, serif"><span lang="en-GB"><i>++macro</i></span></font><font face="Calibri, serif"><span lang="en-GB">
command follow next, and have a similar format, e.g:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#define
MACRO_2 &quot;\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">&quot;</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/*&lt;-End
of macro 2*/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Once
again, the required command sequence must be placed between the two
quotes and after the first ‘/’ and be terminated with a ‘\n’
or ‘\r’ delimiter.  Each line must be wrapped with ‘\’. </span></font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">There
is a slightly shorter method of defining a macro by placing all
commands on a single line. For example this:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#define
MACRO_1 &quot;++addr 7\n++auto 1\n*RST\n:func 'volt:ac'&quot;</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Is
exactly the same as this:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#define
MACRO_1 &quot;\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">++addr
7\n\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">++auto
1\n\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">*RST\n\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">:func
'volt:ac'\</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">&quot;</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
first definition is more condensed and requires no line wrap
characters, but it is perhaps easier to see what is going on in the
latter example. Either will function just the same and take up the
same amount of memory.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
macro definition area provided in the sketch ends with:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">#endif</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/*****
^^^^^^^^^^^^^^^^^^^^ *****/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/*****
AR488 MACROS SECTION *****/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB">/********************************/</span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Anything
outside of this section does not relate to macros.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Provided
that the commands have been specified correctly and the syntax is
correct, the sketch should compile and can be uploaded to the
Arduino. The start-up macro will run as soon as the upload is
completed so the instrument should respond immediately. Please be
aware that, unless serial reset has been disabled, it will run again
when a USB serial connection is made to the interface. The instrument
will probably respond and reconfigure itself again.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Please
note that, although AR488 interface ++ commands are verified by the
interface, and will respond accordingly, there is no sanity checking
by the interface of any direct instrument commands. These command
sequences are sent directly to the instrument, which should respond
as though the command sequence were typed directly into the terminal
or sent from a suitable instrument control program. Please consult
the instrument user manual for information about the behaviour
expected in response to instrument commands.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">Macro
sequences can include any number delimiter separated of commands, but
any individual command sequence should not exceed 126 characters.
This may be particularly relevant to SCPI commands which can be
composed of multiple instructions separated by colons.</span></span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15085_900281167"></a>SN7516x
GPIB Transceiver Support</h2>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Support
for the SN75160 and SN75161 GPIB transceiver integrated circuits can
be enabled by uncommenting the following line:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//#define
SN7516X</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
pins used to control the ICs are defined in the section that follows:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#ifdef
SN7516X</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> 
<font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
SN7516X_TE 6</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">//
 #define SN75161_DC 13</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#endif</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm; page-break-before: always">
<font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Specify
the pin to be used for the SN7516X_TE signal. The above example shows
pin 6 being used and this is connected to the talk-enable (TE) pin on
</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><b>both</b></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
ICs. The SN75161 handles the GPIB control signals and in addition to
the TE pin, also has a direction-control (DC) pin. This is used to
determine controller or device mode operation. A GPIO pin can be
assigned to drive this pin, in which case the SN75151_DC definition
shown above should be uncommented and an appropriate GPIO pin number
assigned.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Alternatively,
since the REN signal is asserted in controller mode and un-asserted
in device mode, this signal can be used to drive the DC pin of the
SN75161. In this case, the SN75161_DC definition should remain
commented out and the GPIO pin assigned to the REN signal should be
connected to both DC and REN on the SN75161 IC. There is one small
caveat when using this configuration. The custom  </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">++REN</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
command, which is used to turn the REN line on and off, cannot be
used and will just return:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">Unavailable</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">If
a separate GPIO pin is used to control DC then the ++REN command will
return the status of REN as usual. (See </span></span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">++REN</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">
in the </span></span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Custom
Comands</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">
section of the </span></span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">Command
Reference</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-style: normal"><span style="font-weight: normal">).</span></span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15087_900281167"></a>Custom
Board Layout Section</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">The
custom board layout section in the Config.h file can be used to
create a custom pin layout for the AR488. This can be helpful for
non-Arduino boards and where an adjustment to the layout is required
in order to accommodate additional hardware. By default, the
definition implements the Uno layout:</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO1  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>A0</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 1  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO2  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>A1</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 2  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO3  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>A2</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 3  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO4  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>A3</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 4  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO5  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>A4</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 13 */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO6  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>A5</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 14 */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO7  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>4</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
  /* GPIB 15 */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DIO8  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>5</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
  /* GPIB 16 */</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
IFC   </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>8</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
  /* GPIB 9  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
NDAC  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>9</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
  /* GPIB 8  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
NRFD  </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>10</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 7  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
DAV   </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>11</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 6  */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
EOI   </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>12</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
 /* GPIB 5  */</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
SRQ   </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>2</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
  /* GPIB 10 */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
REN   </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>3</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
  /* GPIB 17 */</span></span></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">#define
ATN   </span></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><b>7</b></span></font></font><font face="Courier New, serif"><font size="2" style="font-size: 10pt"><span lang="en-GB"><span style="font-weight: normal">
  /* GPIB 11 */</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">To
make use of a custom layout, </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">AR488_CUSTOM</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
must be selected from the list of boards at the beginning of the
Config.h file and the pin numbers/designations in the centre column
(shown in bold) should be configured as required.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">Please
note that on some MCU boards, a number of GPIO pins may not be
available as inputs and/or outputs despite a pad or connector being
present. Please check the board documentation. Sometimes such
information is revealed only in online forum discussions or blogs.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">When
</span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">AR488_CUSTOM</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
is defined, interrupts cannot be used to detect pin states and
therefore </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">USE_INTERRUPTS</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
will not be defined and interrupts will not be activated. Pin states
will be checked on every iteration of </span></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><i><span style="font-weight: normal">void
loop()</span></i></span></font></font><font face="Calibri, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB"><span style="font-weight: normal">
instead.</span></span></font></font></p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h1 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15089_900281167"></a>
Building an AR488 GPIB Interface</h1>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15091_900281167"></a>Overview</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Construction
of an Arduino GPIB interface is relatively straightforward and
requires a supported single Arduino board, a length of cable that is
at minimum 16-way and preferably screened, and an IEEE488 connector.
An old GPIB cable could be re-purposed by removing one end, or an old
parallel printer cable could be used, in which case a separate 24-way
IEEE488 connector will need to be purchased.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">New
GPIB/IEEE488 cables are expensive. Cheaper cables can be found from
various sellers on eBay. Connectors can be found by searching for
‘Centronics 24’ rather than ‘IEEE488’ or ‘GPIB’. In the
UK, RS Components sell these as part number 239-1207, for £2.86.
They can also be found on eBay. Old parallel printer cables can still
be found on charity/thrift shops or on market stalls.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">For
connection details and wiring diagrams for specific boards, please
see:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><span lang="en-GB">	Appendix A – Uno
and Nano (also Logic Green LGT8F328P)</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><span lang="en-GB">	Appendix B – Mega
2560</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm">
<font face="Calibri, serif"><span lang="en-GB">	Appendix C – Micro
32u4</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Ideally,
in a GPIB cable, ground pins 18, 19, 20, 21, 22, 23 should be
connected to a ground wire that forms a twisted pair with the DAV,
NRFD, NDAC, IFC, SRQ and ATN control wires, and a shielded twisted
pair cable with sufficient multiple pairs would be required. However,
if such a cable is not available, then linking them together and
connecting them to GND on the Arduino side should suffice, especially
if sufficient numbers of conductors are not available.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Further
information can be found by following the links below:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-left: 1.25cm; margin-bottom: 0cm">
<font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">Additional
<a href="https://www.electronics-notes.com/articles/test-methods/gpib-ieee-488-bus/pinout-pin-connections.php">GPIB
pinout information - Link 1</a></span></font></u></font></p>
<p class="western" style="line-height: 100%; margin-left: 1.25cm; margin-bottom: 0cm">
<font color="#0000ff"><u><font face="Calibri, serif"><span lang="en-GB">Additional
<a href="https://allpinouts.org/pinouts/connectors/buses/ieee-488-gpib-hpib/">GPIB
pinout information - Link 2</a></span></font></u></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Once
the cable has been completed, the sketch should then be downloaded to
the Arduino board and the interface should be ready to test.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">In
order to provide multi-platform compatibility, the AR488 firmware
sketch is modular and comes in several files:</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm; page-break-before: always">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<dl>
	<dl>
		<dd>
		
Filename: | Purpose:
-- | --
AR488.ino | This is the main 					AR488 firmware sketch
AR488_Config.h | This is the 					configuration file. All configuration options are set here.
AR488_ComPorts.h | Communication ports header file
AR488_ComPorts.cpp | Communication ports implementation
AR488_Eeprom.h | EEPROM functions header file
AR488_Eeprom.cpp | EEPROM functions implementation
AR488_GPIBbus.h | GPIB functions header file
AR488_GPIBbus.cpp | GPIB functions implementation
AR488_Layouts.h | Board layout header file
AR488_Layouts.cpp | Board layout functions 					implementation


<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"> <font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">To
check the extended fuse setting, the following AVRDUDE command line
can be used:</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">UNO/NANO:</span></span></font></p>
<p class="western"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">avrdude
-P /dev/ttyACM0 -b 19200 -c usbasp -p m328p -v</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">MEGA
2560:</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">avrdude
-P /dev/ttyACM0 -b 115200 -c usbasp -p m2560 -v</span></span></font></p>
<p class="western" style="font-style: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">MEGA
32u4:</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">avrdude
-P /dev/ttyACM0 -b 115200 -c usbasp -p m32u4 -v</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">The
ATMega328p part can be specified as </span></span></font><font face="Calibri, serif"><span lang="en-GB"><i>-p
m328p</i></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
or </span></span></font><font face="Calibri, serif"><span lang="en-GB"><i>-p
atmega328p</i></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">.
The Mega 2560 and Mega 32u4 can also be specified using either
convention. If your Arduino has a 328pb processor IC, then this will
have a different signature to the 328p and the -p parameter needs to
be specified as </span></span></font><font face="Calibri, serif"><span lang="en-GB"><i>-p
m328pb</i></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">
or </span></span></font><font face="Calibri, serif"><span lang="en-GB"><i>-p
atmega328pb</i></span></font><font face="Calibri, serif"><span lang="en-GB"><span style="font-style: normal">.</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" style="font-weight: normal; line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<h1 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15114_900281167"></a>
USB-to-Serial UART ICs and Handshaking</h1>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">Most Arduino boards have a serial ports.
Some, like the Mega 2560 even have multiple serial ports. In order to
communicate over USB with a PC, most boards will also have a
Universal Asynchronous Receiver Transmitter (UART) chip to implement
the Serial to USB connection. The chip manages the serial
transmission of data as well as handshaking between device.</font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">Handshaking is a process for signalling
between devices to indicate when they are ready to receive or send.
It prevents data from being lost by one device still trying to send
while the other is not yet ready to receive. It also provides a means
to ensure that buffers are managed so that they are not overrun. Most
commonly when computer programs want to communicate over a serial
port, they will make use of two signals – Clear-to-Send (CLS) and
Ready-to-Send (RTS). P</font><font face="Calibri, serif"><span lang="en-GB">rograms
will assert RTS to indicate that they are ready to send and then
check the CTS response to confirm that the interface is ready to
accept data</span></font><font face="Carlito, serif"><span lang="en-GB">
before sending anything. As soon as CTS is de-asserted, the program
will stop sending.</span></font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">Not all UART chips and boards are
implemented equally and some do not provide handshaking at all. While
handshaking may not be a problem when only a few bytes of data are
being sent, it can become an issue where larger volumes of data need
to be sent to or from the Arduino over the  USB-to-serial connection.
The serial buffer on most MCU boards is very small. On the Uno, Nano
and Leonardo, it is only 64 bytes in size. As can be appreciated,
without any mechanism to control the data throughput, it is likely
that this buffer will overflow very quickly. The result is likely to
be  data loss. The transmission of data then becomes incomplete and
garbled.</font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">From the perspective of a desktop
computer or laptop operating system it may look like the connection
is being made to a serial port, in actuality this device is
implemented as a virtual serial port running over a USB connection,
with the UART chip on the Arduino handling the incoming connection.
</font><font color="#000000"><font face="Carlito, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">B</span></font></font></font><font face="Carlito, serif">y
default, many clone Arduino boards do not implement a method to
control data flow. Because of this, </font><font color="#000000"><font face="Carlito, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">w</span></font></font></font><font face="Carlito, serif">hen
sending a larger volume of data such as a file, the computer will
keep on sending data to the Arduino regardless of whether the MCU can
accept it or not. If the MCU cannot accept the data, it is simply
lost. This problem can be further compounded when data has to be then
sent onward from the MCU. For example, if the Arduino were sending to
a plotter, the MCU may need to wait for the plotter to process the
information already in its buffer before sending it further data.
However, it has no way of signalling the serial port to halt
transmission until the plotter is ready. Once again, data loss
results because the computer will continue sending regardless.</font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">A method to control the flow of data at
the serial port is therefore essential. </font><font color="#000000"><font face="Carlito, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">T</span></font></font></font><font face="Carlito, serif">his
can be implemented in hardware or in software. One common hardware
approach to serial flow control is to use a pair of additional wires
or signals to transmit Request to Send (RTS) and Clear to Send (CTS)
signals which are defined in the RS232 protocol. UART chips often
implement these signals and present them to the PC virtually as part
of the virtual serial port implementation.</font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">Alternatively, a software method known as
XON/XOFF can be used. XON/XOFF flow control. XON/XOFF does not
require additional wires but uses ASCII characters DC1 (decimal 17,
hex 0x11) to resume transmission and DC3 (decimal 19, hex 0x13) to
pause transmission. This can work fine for text data which does not
include those special characters, but might be a problem when
transmitting binary data. This is because binary data can include any
byte of a value between 0 and 255, which would  include the
characters just mentioned. For this reason, XON/XOFF can only
reliably be used when sending text data. The advantage of the
hardware RTS/CTS method is that it can be used with both text and
binary data. Whichever method is used, each party on the serial line
can exchange signals to pause and restart the transmission. This is
known as a handshaking protocol. For this reason, XON/XOFF is very
rarely used nowdays.</font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">When serial is implemented over USB, no
additional wires are used as the serial port is implemented virtually
over the USB protocol, however in order to use RST/CTS signals, these
signals must be accessible somewhere. Unfortunately, by default, many
alternative Arduino boards do not support serial handshaking using
RTS/CTS signalling by default. Commonly used clone boards have on
board a serial UART IC such as the CH340 or the Holtek HT42B534 which
exposes the RTS and CTS pins, but these pins are usually not
connected anywhere. It is, of course possible that the CH340G could
be c<img src="file:///tmp/lu3045083xae.tmp/lu3045083xfe_tmp_e97a43bbc0c067aa.png" name="Image1 Copy 1" align="left" width="180" height="158" border="0"/>
onnected
to GPIO pins in order to list16 pten to the RTS signal from the
remote computer and send it a CTS signal. On the Holtek chip, the CTS
pin does not appear to be functional and remains asserted
continuously.</font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">It is also possible to obtain a
USB-to-Serial breakout boards, for example, </font><font color="#000000"><font face="Carlito, serif"><font size="3" style="font-size: 12pt"><span lang="en-GB">t</span></font></font></font><font face="Carlito, serif">he
most common one of these is the FT232RL USB2.0 to TTL Serial Adapter
breakout board, but there are others such as one based on the CP2102
or Prolific UART chips.</font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif">While serial communications are
problematic when using the CH340 or the Holtek HT42B534 chips, they
generally </font><font face="Calibri, serif"><span lang="en-GB">work
well with FTDI, CP2102 and Prolific chips.</span></font></p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<br/>

</p>
<p class="western" align="left" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif"><span lang="en-GB"><span style="font-weight: normal">Thankfully
Holtek chips are not found very often, but they might be present on
some Logic Green LGT8F328P boards. While the GPIB interface will run
on the LGTF328P board, serial handshaking is not possible with the
Holtek UART chip.</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15116_900281167"></a>CH340G
Serial UART</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
CH340G chipset present in many Arduino compatible boards does not
respond with the CTS signal. There appear to be two possible
workarounds, one of which requires very good soldering skills. The
RTS and CTS signals are exposed via pins 14 and 9 respectively on the
CH340G chip. While pin 9 connects to an easily accessible pad for
soldering, pin 14 is not connected to anywhere and because it is very
small, attaching a wire to it is rather tricky. For this reason,
workaround 2 is easier to implement. Disclaimer: please proceed only
if you are confident in your soldering skills. I take no
responsibility for damaged Arduino boards so if in doubt, ask a
qualified or skilled person for assistance.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"></h3>
<h3 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15118_900281167"></a>
Workaround 1</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">The
workaround requires that pin 14 be connected to pin 9 on the CH340G
chip. When RTS is asserted by the host over USB, the signal is passed
to the RTS output on pin 14 of the CH340G. This signal would
ordinarily be passed to a serial hardware device which would respond
by sending a response to the CTS input on pin 9 of the the CH340G to
indicate that it is ready to send. The workaround passes this signal
back to the CTS input via the link so that a CTS response will always
be echoed back to the host over USB. While this does not provide
proper RTS/CTS handshaking, it does allow the interface to respond
with a CTS signal and, in turn, the host to be able to accept
responses to the commands sent to the interface, even when RTS/CTS
handshaking is used.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15120_900281167"></a>Workaround
2</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Pin
9 of the CH340G needs to be connected to GND. This will keep CTS
signal asserted on the Arduino at all times, so again, proper
handshaking is not provided. Simply solder a short wire to the pad
and connect to a convenient ground point.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">A
big thanks goes to Hartmut P</span></font><font face="Calibri, serif"><span lang="en-GB">ä</span></font><font face="Calibri, serif"><span lang="en-GB">sler,
who is currently looking after the EZGPIB program, for informing me
that the CH340G exposes the RTS/CTS signals via pins and that it
might be possible to make use of these pins to devise a solution.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15122_900281167"></a>FTDI
UART (FT232RL)</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">Arduino
boards that contain the ATMEGA MEGA 16u2 chip are recognized as FTDI
serial devices. The functionality provided by the FTDI chip is
embedded within this 16u2 chip. This chip does not expose the RTS/CTS
signals so the CH340 style modification is not possible nor is
actually required in order for it to be able to work with the KE5FX
toolkit. An Arduino board running with the 16U2 chip running AR488
will work fine with the KE5FX GPIB toolkit, but for some reason.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB">For
some reason, Arduino boards running the 16u2 chip are not recognized
by the EZGPIB program.</span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15124_900281167"></a>CP2102
UART</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Calibri, serif"><span lang="en-GB"><span style="font-weight: normal">Boards
such as the ESP32 that have the CP2102 chip on board should work fine
over USB, although, of course, it would no doubt be desirable to
operate over WiFi.</span></span></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h1 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15126_900281167"></a>
AR488 Bluetooth Support</h1>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15128_900281167"></a>The
HC05 and HC06 Modules</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">B<img src="file:///tmp/lu3045083xae.tmp/lu3045083xfe_tmp_f92be8ee69051ce2.jpg" name="Picture 20" align="left" hspace="12" vspace="1" width="116" height="106" border="0"/>
luetooth
is a common short range wireless connection technology for connecting
devices and sending data. Bluetooth devices can typically communicate
over distances not exceeding 10 metres, although some devices can
communicate over greater distances. In order to communicate with each
other, Bluetooth devices must be paired. Once paired, the device
facilities can be discovered and a connection established.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">Bluetooth
transceiver modules such as the HC05 and HC06 can be connected <img src="file:///tmp/lu3045083xae.tmp/lu3045083xfe_tmp_3d0409351003642b.png" name="Picture 23" align="left" hspace="12" vspace="1" width="208" height="174" border="0"/>
to
an Arduino quite easily and manually configured to provide a wireless
connection in place of the USB cable. These boards come as either the
transceiver board itself with soldered edge connectors only and
requiring a DC 3.3V supply, or,   mounted on an “adapter” or
“breakout” board (as shown opposite) with external pin connectors
at one end and which can be supplied directly with 5V. </font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
AR488 supports auto-configuration of the HC05 Bluetooth breakout
board for Arduino. This board can be just connected to the serial
port of the Arduino and the configuration set in AR488_Config.h file.
The HC05 board will be then configured automatically on start-up.
Ideally the board would be connected to the RX and TX pins of a
second serial port, e.g. Serial1 on the 32u4 or Serial1/Serial3 on
the Mega 2560.  The HC06 module does not support master mode, so
auto-configuration is not possible with the HC06. However, either the
HC05 and HC06 breakout boards or modules can be configured manually
if required and used with the AR488.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
HC05 and HC06 modules have a very similar appearance, but the HC05
can be identified by the fact that it has six pins, while the HC06
has only four.  There is no EN or STATUS pin on the HC06.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">Unlike
most Arduino boards, which are supplied with 5V DC as is <img src="file:///tmp/lu3045083xae.tmp/lu3045083xfe_tmp_fd3109bc3c75dc28.png" name="Picture 22" align="left" hspace="12" vspace="1" width="103" height="89" border="0"/>
common
to all USB devices, the HC05 module requires a 3.3V supply. The
“adapter” or “breakout” board provides a 3.3V regulator for
this purpose so it can be supplied with 5V, however, the serial input
and output as well as the enable pin still operate at a 3.3V
signalling level as indicated by the ‘LEVEL:3.3V’ marked on the
board. Applying 5V to these pins can damage the module and while some
tutorials do show these connected directly to the RX/TX pins on the
Arduino, this is not recommended and ideally, a level shifter should
be used. This can be made quite easily but ready made boards such as
the one shown opposite can also be purchased. Such boards usually
have 4 “channels” (HV1-HV4 and corresponding LV1-LV4) which is
sufficient for our purposes. There are 4 transistors across the
centre and 6 soldered connectors along each edge. They board is
usually supplied with a row of pins which can be soldered to the
connectors if required or wires can be soldered to the board
directly. The HV side is connected to the Arduino and the LV side to
the HC05.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
level shifter board is easily supplied from the 5V and 3.3V pins on
the Arduino with the 5V pin connected to HV and 3.3V pin connected to
LV. The GND connector must be connected to the Arduino GND pin as
well as the HC05 GND pin. Either one or both GND connectors on the
level shifter can be used as they are linked together. The Arduino
TX, RX and enable pin connections are made to one of the HV side
channels and connections to the HC05 Bluetooth board are made to the
corresponding LV side channel. It does not matter which actual
channel numbers are used for which function so long as TX on the
Arduino connects with RX on the HC05, RX on the Arduino to the TX on
the HC05 and EN on the HC05 connects to the GPIO pin configured for
this purpose on the Arduino, all connections being made via
correspondingly numbered HV/LV channel on the level shifter.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
HC05 breakout board requires 5 connections in total including 5V DC
power to VCC, GND, TXD, RXD and EN or “Enable” that enables the
Arduino master mode required for configuration. In the example shown
below, the EN pin is connected via the level shifter to pin 6 on the
Uno, but any spare Arduino GPIO pin can be used. The pin marked STATE
is left disconnected.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">Factory
set serial communication speeds also seem to vary and while some
modules operate at 38400 baud, others seem to require a 9600 baud
connection. The AR488 Bluetooth module will automatically detect the
default speed and set it to the configured speed.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
Bluetooth HC05 transceiver breakout board requires three channels.
The diagram below is an example of how an Arduino Uno might be wired
to the HC05 module:</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><img src="file:///tmp/lu3045083xae.tmp/lu3045083xfe_tmp_7b3471d034bfb7a8.png" name="Image2 Copy 1" align="left" width="558" height="437">
  <br clear="left"/>
</img>
<br/>

</p>
<p class="western" align="center" style="line-height: 100%; margin-bottom: 0cm">
<font face="Carlito, serif"><font size="2" style="font-size: 10pt"><i>Diagram
of the Arduino to HC05 connections</i></font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">Clones
of the Pro Micro board do not have a 3.3V regulator on board, so a
3.3V supply will have to be provided separately. </font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15142_900281167"></a>Enabling
Bluetooth on the AR488</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
Bluetooth feature is disabled by default, but can be enabled by
removing the comment characters ‘//’ preceding the definition for
AR_SERIAL_BT_ENABLE within the data port configuration section within
the AR488_Config.h file:</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><br/>
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">//#define
AR_SERIAL_BT_ENABLE 12        // HC05 enable pin</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">//#define
AR_SERIAL_BT_NAME &quot;AR488-BT&quot;  // Bluetooth device name</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">//#define
AR_SERIAL_BT_CODE &quot;488488&quot;    // Bluetooth pairing code</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><br/>
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><font face="Carlito, serif">so
that it becomes:</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><br/>
<br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">#define
AR_SERIAL_BT_ENABLE 12        // HC05 enable pin</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">#define
AR_SERIAL_BT_NAME &quot;AR488-BT&quot;  // Bluetooth device name</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">#define
AR_SERIAL_BT_CODE &quot;488488&quot;    // Bluetooth pairing code</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0.15cm"><br/>
<br/>

</p>
<p class="western" style="line-height: 100%; margin-top: 0.1cm; margin-bottom: 0.45cm">
<font face="Carlito, serif">This will activate the Bluetooth
auto-configuration. Set the pin number to the number of the GPIO pin
that will be used to control the EN pin on the HC05.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
default baud rate can be set to anything that the Arduino and the
HC05 board will support. Please note that there are no double quotes
around this parameter.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
default pairing device name is </font><font face="Carlito, serif"><i>AR488-BT</i></font><font face="Carlito, serif">,
but this can be changed to anything desired by the following line: </font>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 115%; margin-bottom: 0.15cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">#define
AR_SERIAL_BT_NAME &quot;AR488-BT&quot;</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">where
</font><font face="Carlito, serif"><i>AR488-BT</i></font><font face="Carlito, serif">
is replaced by whatever string is desired.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
default paring code is </font><font face="Carlito, serif"><i>488488</i></font><font face="Carlito, serif">,
but this can be changed by modifying the number in quotes after the
</font><font face="Carlito, serif"><i>AR_BT_CODE</i></font><font face="Carlito, serif">
keyword:</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Courier New, serif"><font size="2" style="font-size: 10pt">#define
AR_SERIAL_BT_CODE “488488”</font></font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
code must be enclosed in double quotes and must be at least 6 digits
long.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm; page-break-before: always">
<font face="Carlito, serif">The diagram above shows a Uno wired up to
a HC05 connector. It should be noted that the Uno and Nano have only
one UART and the 328p has only one set of Tx/Rx pins. Since the
serial protocol was designed for 1:1 connections, on these Arduino
boards, USB and Bluetooth should not be used at the same time. The
sketch must be uploaded to the Arduino prior to the The HC05 being
connected to the Tx/Rx pins, otherwise the upload will fail. Once the
sketch has been uploaded, the module can then be connected and both
Arduino and HC05 module powered up. This is not a problem where an
Arduino has additional serial ports available such as the 32u4 and
the Mega 2560. The HC05 can be connected to a secondary port and the
USB port used to program as normal.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western"><a name="__RefHeading___Toc15144_900281167"></a>Power-up
and Detection</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">Once
the sketch has been configured and uploaded to the board and the HC05
Bluetooth module connected up, the AR488 can be powered up. On
start-up it will automatically detect the baud rate of the HC05
module and configure it. By default, the AR488 will appear as a
Bluetooth device called </font><font face="Carlito, serif"><i>AR488-BT,
</i></font><font face="Carlito, serif">but otherwise should appear
with the configured name. On Windows, it may appear as “Other
device” until the screen is refreshed.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">The
first time that the HC05 board is used, the LED on the HC05 board
will initially blink slowly for a few seconds. The internal LED on
the Arduino should then blink twice to indicate that the baud rate
has been successfully detected, and following that, 3 more times to
indicate that configuration has been successful. A few moments after
this, the LED on the HC05 should begin flashing rapidly to indicate
that it has switched to slave mode and is ready for pairing.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">On
subsequent power-up, the LED on the HC05 board will initially blink
slowly for a few seconds. The Arduino internal LED will blink twice
to indicate successful auto-detection of the baud rate, and then once
to indicate that the configuration has not changed.  The LED on the
HC05 will then blink rapidly to indicate that it has switched to
slave mode and the module is ready for pairing.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">If
the any of the Bluetooth configuration parameters are changed in the
sketch, the AR488 will perform the auto-configuration process again.
If nothing has changed, the auto-configuration process is skipped and
the HC05 board just goes into slave mode.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">Once
paired, the LED on the HC05 board will blink twice every few seconds.</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h2 class="western" style="page-break-before: always"><a name="__RefHeading___Toc15146_900281167"></a>
Pairing the AR488 Bluetooth Interface</h2>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<h3 class="western"><a name="__RefHeading___Toc15148_900281167"></a>Windows
10</h3>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">Go
to </font><font face="Carlito, serif"><i>Windows Settings</i></font><font face="Carlito, serif">
(the cog icon on the left of the windows menu) and select </font><font face="Carlito, serif"><i>Devices</i></font><font face="Carlito, serif">:</font></p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><img src="file:///tmp/lu3045083xae.tmp/lu3045083xfe_tmp_5090a45c31489004.png" name="Picture 3" align="bottom" width="517" height="362" border="0"/>
</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><br/>

</p>
<p class="western" style="line-height: 100%; margin-bottom: 0cm"><font face="Carlito, serif">This
opens the </font><font face="Carlito, serif"><i>Bluetooth &amp; other
devices</i></font><font face="Carlito, serif"> dialogue:</font></p>
</body>
</html> Table of Contents
The AR488 GPIB Controller	5
Introduction	5
Driver Installation	6
Firmware Upgrades	6
Wireless Operation	7
Bluetooth	7
WiFi	7
Client Software	7
Applications	8
GPIB	8
A Brief Overview	8
GPIB Addressing	9
Operating Modes	9
Controller Mode	9
Device Mode	10
Transmission of Commands and Data	10
Sending Data and Special Characters	11
Receiving Data	11
Interrupting Transmission of Data	12
Listen-only (LON), Talk-only (TON) and Promiscuous modes	12
Configuration	13
The Configuration File	13
Board Selection	13
Serial Port Configuration	14
Hardware Serial Ports	14
Software Serial Library	15
Enabling Bluetooth Support	16
Configuring the Debug Serial Port	16
Serial Handling in Applications and Scripts	18
Macro Support	18
SN7516x GPIB Transceiver Support	21
Custom Board Layout Section	22
Building an AR488 GPIB Interface	24
Overview	24
Multiple Arduino Interfaces on the Bus	26
SN7516x GPIB Transceiver Integrated Circuits	26
Arduino Brownout Detection Setting	27
USB-to-Serial UART ICs and Handshaking	29
CH340G Serial UART	30
Workaround 1	31
Workaround 2	31
FTDI UART (FT232RL)	31
CP2102 UART	31
AR488 Bluetooth Support	32
The HC05 and HC06 Modules	32
Enabling Bluetooth on the AR488	34
Power-up and Detection	35
Pairing the AR488 Bluetooth Interface	36
Windows 10	36
Linux	42
Troubleshooting Information for Linux	44
Working With Third Party Software	47
EZGPIB and the Arduino Bootloader	47
Solution 1 - Capacitor	47
Solution 2 – Hacking the EZGPIB Binary	48
The KE5FX Toolkit	50
Command Reference	51
+addr	51
++allspoll	52
++auto	53
++clr	54
++dcl	54
++default	55
++eoi	56
++eor	57
++eos	58
++eot_enable	58
++eot_char	59
++eot_char	60
++flags	61
++fndl	62
++help	63
++id	64
++idn	65
++ifc	65
++llo	66
++loc	67
++lon	68
++macro	69
++mode	70
++ppoll	71
++prom	72
++read	73
++read_tmo_ms	74
++ren	74
++repeat	75
++rst	76
++savecfg	77
++send	78
++spoll	79
++srq	79
++srq	81
++srqauto	82
++status	83
++tct	84
++ton	85
++trg	86
++ver	86
++verbose	87
++xdiag	88
Appendices	90
A – ATMega328P Boards	91
Connection details for UNO and Nano	91
Wiring diagram	92
B - ATMega2560 boards	94
Connection details for layout AR488_MEGA2560_D	94
Connection details for layout AR488_MEGA2560_E1	96
Connection details for layout AR488_MEGA2560_E2	97
Wiring Diagram for layout - AR488_MEGA2560_D	98
Wiring Diagram - layout E1 and E2	99
E1/E2 layout end header pinout details	100
C – ATMega32u4 Boards	101
Connection details for the Arduino Micro	101
Connection details for the Leonardo R3	103
D – Raspberry RP2040/RP2350 Boards	104
Connection details for Raspberry Pico/W layout RAS_PICO_L1	104
Connection details for Raspberry Pico/W layout RAS_PICO_L2	106
E – Espressif ESP32 Boards	108
Connection details for layout ESP32_DEVKIT1_WROOM_32	108
Connection details for layout ESP32_TTGO_T8_161	109
Connection details for layout ESP32_LOLIN32_161	110
Connection details for layout ESP32_ESP32DEV	111
F – MightyCore ATMega644/1284 Boards	112
Connection Details for layout AR488_MEGA644P_MCGRAW	112
G - IEEE Connector Pinout	113

The AR488 GPIB Controller

Introduction

The AR488 GPIB controller is an Arduino-based controller for interfacing with IEEE488 GPIB devices. The code has been tested on Arduino Uno and Nano 328p boards, the Mega 2560 board, Micro and Leonardo 32U4 boards and MicroCore ATMega644 and ATMega1024 boards. It provides a low cost alternative to other commercial interfaces. There is also a forked version for the ESP32 which can be found here:

https://github.com/douardda/AR488/tree/esp32

A list of other related projects and utilities built by others can be found here:

https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg2184323/#msg2184323

To build an interface, at least one of the aforementioned Arduino boards will be required to act as the interface hardware. Connecting to an instrument will require a 16 core cable and a suitable IEEE488 connector. This can be salvaged from an old GPIB cable or purchased from electronics parts suppliers. Alternatively, a PCB board can be designed to incorporate a directly mounted  IEEE488 connector.

The project can be expanded by optionally adding the SN75160 and SN75161 GPIB transceiver integrated circuits. These devices provide proper tri-state IO and buffering between the Arduino and the GPIB bus. Details of construction as well as mapping of the Arduino pins to GPIB control signals and the data bus are explained in the Building an AR488 GPIB Interface section.
 
The interface firmware supports standard Prologix commands (with the exception of ++help) and adheres closely to the Prologix syntax, but there are some minor differences. In particular, due to issues with the longevity of the Arduino EEPROM memory, the ++savecfg command has been implemented differently. A number of additional custom commands have also been implemented. Details of all commands can be found in the Command Reference section.

The Table of Contents section of this document is hyperlinked. Use Ctrl + Right-Click on the mouse to go directly to the relevant section of the document.



Driver Installation

In order to be able to connect to a computer via USB, the above mentioned boards will usually have an on-board serial to USB converter chip. Windows 7, Windows 10 and Windows 11 will automatically recognize the 16u2 chip used on genuine Arduino boards as well as the CHG340G chips used on alternative boards. It will also recognize the FT232RL adapter board as well as the CP2102 aused on the ESP32. Windows should automatically install the appropriate driver from Windows Update and then present a COM port.

The official source for FTDI drivers is here:
https://www.ftdichip.com/FTDrivers.htm

The VCP driver provides a virtual COM port for communication while the D2XX (direct) driver allows direct access via a DLL interface.

The official CH340G driver source is here:
http://www.wch.cn/download/CH341SER_EXE.html

The official CVP2102 driver can be found here:
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

There seems to be no official driver source for the 16u2 chip.

Modern versions of Linux such as Mint, MX and Ubuntu contain these driver modules in the kernel and so will automatically recognize both chipsets.

There is also an interesting alternative Nano board made by Logic Green. This has an LGT8F328P (328p) clone MCU capable of twice the speed of the Nano. The UART is a Holtek HT42B534-2 IC. This UART chip does not appear to be officially supported in Linux seem to be recognized by the Kernel. There seems to be no official driver source for the Holtek chip but it should be recognized by Windows.


Firmware Upgrades

The firmware is updated by compiling the source in the Arduino IDE and then uploading the compiled code over USB, but an AVR programmer can also be used to upload the compiled firmware binary to the Arduino microcontroller.

Updates are available from https://github.com/Twilight-Logic/AR488


Wireless Operation

Bluetooth

The AR488 interface can communicate using a Bluetooth HC05 master module. The HC05 module supports command mode and can be auto-configured by the AR488 sketch using serial communication. Details of how to enable and configure this feature can be found in the Configuration and Bluetooth sections. While it is possible to use the HC06 slave module to provide Bluetooth communication, the slave module does not support command mode so cannot be configured remotely by the AR488 sketch. It has to be configured manually. For this reason, the master module is recommended.

WiFi

David Douard has produced fork of the AR488 project running on an ESP32. His project can be found here:

https://github.com/douardda/AR488-ESP32/tree/esp32


Client Software

The interface can be accessed via a number of software client programs.

Serial Terminal software:
https://www.putty.org/

EZGPIB:
http://www.ulrich-bangert.de/html/downloads.html

KE5FX GPIB Toolkit (GPIB Configurator):
http://www.ke5fx.com/gpib/readme.htm

Python scripts and almost anything that can access the Prologix adapter

Terminal clients connect via a virtual COM port and should be set to 115200 baud, no parity, 8 data bits and 1 stop bit when connecting to the interface. On Linux, the port will be a TTY device such as /dev/ttyUSB0 or /dev/ttyACM0.

Specific considerations may apply when using an Arduino based interface with EZGPIB and the KE5FX toolkit. These are described in the Working with EZGPIB and KE5FX section.


Applications

There are a number of compatible applications that can be used with the AR488:

Luke Mester’s Instrument Control Software (HP3478 and WaveTek 178) :
https://mesterhome.com/gpibsw/

Data logging software by Nirav Patel:
https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg3586488/#msg3586488

PyMeasure:
https://www.eevblog.com/forum/projects/ar488-arduino-based-gpib-adapter/msg4604662/#msg4604662
https://pymeasure.readthedocs.io/en/latest/


GPIB

A Brief Overview

GPIB is an early technology designed for interconnecting  computers, peripherals (displays, disks and printers) and instruments originally designed by HP and known as the Hewlett-Packard Interface Bus (HPIB). This was later published by the Institute of Electrical and Electronics Engineers as document IEEE488/1975. It became adopted by other companies and became known as the General Purpose Interface Bus (GPIB). The standard has been updated and released as IEEE488.1 and later IEEE488.2.

The GPIB bus is a parralel bus consisting of 8 data signals to transmit characters plus 8 control signals. It uses relatively heavy 24 way cables terminated with a 24-way Centronics connector. Modern implementations can run over Ethernet cables. 

There have been further enhancements to the Standards for Programmable Instrumentation (SCPI) and National Instruments “high speed 488”. Some interesting historical and technical information can be found here:

https://www.hp9845.net/9845/tutorials/hpib/

Full details of the standard can be found here:

https://webuser.unicas.it/misure/MAQ_OLD%20(VO)/Dispense/DISP_7STANDARD%20IEEE%20488_2%201992.pdf

GPIB Addressing

In order to identify addresses on the bus, each device has to have a GPIB address. GPIB addresses range from 0 to 31, there being 32 available addresses in all. Address 0 is often used by the controller. These are known as primary addresses.

In addition to primary addresses, there is also an expanded addressing scheme known as secondary addressing. This add a second address byte to the primary address. Addresses range from 0 to 31 as for primary addressing but the combination of two address bytes allows a larger number of devices to be addressed.

In order to remote-control an instrument, the controller may send control bytes which also all have values below 32. So how does the instrument it differentiate these values?

When GPIB sends an address over the bus, the value of the byte that it actually sends will depend on whether its a primary address or secondary address. The GPIB bus is not a duplex bus, in other words characters can only be sent in one direction at a time. Therefore, the controller addresses an instrument to either listen or to talk. This is also done by changing the value of the primary address. To address a device to listen, the controller will add 32 (0x20) to the primary address value. To address a device to talk, the controller will add 64 (0x40) to the address value. What this is actually doing is setting bits 5 and 6 of the address byte. When the controller wants to send a secondary address, it adds 96 (0x60) to the address which sets both bits.
In this way the instrument can determine whether it has been addressed to listen, talk or has received a secondary address. This is also why you might see secondary addresses referenced as values between 0-31 or between 96-126. If neither bit is set, then the value is actually below 32 and the instrument interprets this as a control byte.

The AR488 supports both primary and secondary addressing using the ++addr command. It also provides two additional commands (++secread and ++secsend) to simplify sending and receiving data when using a secondary address.


Operating Modes

The interface can operate in both controller and device modes.

Controller Mode

In this mode the interface can control and read data from various instruments including Digital multimeters (DMMs). oscilloscopes, signal generators and spectrum analyzers. When powered on, the controller and sends out an IFC (Interface Clear) to the GPIB bus to indicate that it is now the Controller-in-Charge (CIC).

All commands are preceded with the ++ sequence and terminated with a carriage return (CR), newline [a.k.a. linefeed] (LF) or both (CRLF). Commands are sent to or affect the currently addressed instrument which can be specified with the ++addr command (see command help for more information).

By default, the controller is at GPIB address 0.

As with the Prologix interface, the controller has an auto mode that allows data to be read from the instrument without having to repeatedly issue ++read commands. After ++auto 1 is issued, the controller will continue to perform reading of measurements automatically after the next ++read command is used and using the parameters that were specified when issuing that command.

Device Mode

The interface supports device mode allowing it to be used to send data to GPIB devices such as plotters via a serial USB connection. All device mode commands are supported.


Transmission of Commands and Data

All data from the computer is sent to the interface over the USB to Serial. Commands sent to the interface are prefixed with a double plus sign ++ . Anything sent with this prefix is processed by the command parser. Data to be sent directly to the instrument is not prefixed and is sent directly over GPIB to the instrument. Character sequences are terminated with a line ending character, which is usually CR, LF or CRLF depending on the operating system in use and the terminal software settings. The terminators are stripped by the interface before the data is processed. A terminator corresponding to the configuration of the AR488 interface (see ++eos and ++eoi commands) is then appended before onward transmission over GPIB to the instrument.

Data returned from the instrument is not processed or parsed with one exception. If EOI only is being used as a terminator, a character may be substituted to indicate a terminator depending on the configuration of the ++eot and ++eot_char commands.



Sending Data and Special Characters

Carriage return (CR,  hex 0D, decimal 13), newline [a.k.a linefeed] (LF, hex 0A, decimal 10), escape (hex 1B, decimal 27) and ‘+’ (hex 2B, decimal 43) are special “control” characters. Carriage return and newline terminate command strings and direct instrument commands, whereas the sequence ‘++’ precedes a command token. Special care needs to be taken when sending binary data to an instrument, because we do not want control characters to be interpreted as some kind of action. Rather, they need to be treated as ordinary binary data and transmitted as part of the binary data stream.

When sending binary data, the above mentioned characters must be ‘escaped’ by preceding them with a single escape (hex 1B, decimal 27) byte. For example, consider sending the following binary data sequence:
54 45 1B 53 2B 0D 54 46

It would be necessary to escape the 3 control characters and send the following:

54 45 1B 1B 53 1B 2B 1B 0D 54 46

Without these additional escape character bytes, the special control characters present in the sequence will be interpreted as actions and an incomplete or incorrect data sequence will be sent.

It will also likely be necessary to prevent the interface from terminating the binary data sequence with the usual carriage return, newline or both (0D 0A) as this will confuse most instruments and rely on the EOI signal instead. The command ++eos 3 can be used to turn off the transmission of termination characters. The command ++eos 0 will restore default operation. See the command help that follows for more details.


Receiving Data

Binary data received from an instrument is transmitted over GPIB and then via serial over USB to the host computer PC unmodified. Since binary data from instruments is not usually terminated by CR or LF characters (as is usual with ASCII data), the EOI signal can be used to indicate the end of the data transmission. Detection of the EOI signal while reading data can be accomplished with the ++read eoi command, while an optional character can be added as a delimiter with the
++eot_enable command (see the command help that follows). The instrument must be configured to send the EOI signal. For further information on enabling the sending of EOI see your instrument manual.



Interrupting Transmission of Data

In normal operation, the user issue the ++ command, the instrument responds and data is returned form the instrument over serial. Once the transmission is complete, the next ++ command can be sent. However, under certain conditions when the instrument is addressed to talk, data transmission may continue indefinitely, for example:

    • when eos is set to 3 [no terminator character] and the expected termination character is not received from the instrument
    • ‘read with eoi’ has been configured on the interface but the instrument is not configured to assert eoi
    • auto mode is enabled

If this happens, the interface should still respond to the a double plus followed by an exclamation mark ++! or a command (e.g. ++auto 0 or ++rst). There may be a slight delay before response but data transmission should stop allowing the interface or instrument configuration to be adjusted.


Listen-only (LON), Talk-only (TON) and Promiscuous modes

In device mode, the interface supports “listen-only”, “talk-only” and promiscuous modes (for further details see the ++lon, ++ton and ++prom commands. Talk-only and listen-only modes are non-addressed modes and do not require a GPIB address to be set. Any GPIB address that has already been set is ignored. In either of these modes, devices are not controlled by the CIC. Data characters are sent using standard GPIB handshaking , but GPIB commands are ignored. The bus acts as a simple one way transmission medium. In LON mode, the device is in listen-only mode and will receive any data placed on the bus by a talker in Talk-Only Mode. In TON mode the device is in Talk-Only mode. It can send data only and cannot receive data from other devices on the bus. Only one talker can exist on the bus, but it is possible to have many listeners.

In Promiscuous mode the interface will ignore addressing and receive any data being sent across the GPIB bus and can be used when there is a controller on the bus. It will ignore command bytes and forward only the received data to the serial port.

LON and TON are standard GPIB modes. Promiscuous mode is a custom option provided by the AR488 interface.






Configuration

The Configuration File

Configuration of the AR488 is achieved be editing the AR488_Config.h file. This is a C++ style header file containing various definition statements, also known as ‘define macros’ , starting with keyword  ‘#define’, that can be used to configure the firmware. The AR488_config.h file must be included in the main AR488 sketch as well as any other module header file (e.g. AR488_Layouts.cpp and AR488_Layouts.h) with an include statement:

#include "AR488_Config.h

A number of these definition statements are contained within an #ifdef .. #endif construct, some of which may contain additional #else or #elif elements. The presence of these constructs is necessary and they should not be changed or removed. Only the definitions within them should be  changed as required. Nothing should need to be changed in any other file.

The firmware version is defined at the top of the AR488_Config.h file in the format:

#define FWVER "AR488 GPIB controller, ver. 0.51.09, 20/06/2022"

The #define command is a compiler directive instructing it to store the version string, whoch is contained within the double quotes, in a variable called FWVER. This variable is used to present the version information within the program. It should not exceed 47 characters in length and ideally should also not be changed. If required, the string can be overridden using the ++id command (see the Command Reference).


Board Selection

The AR488 supports a number of Arduino AVR boards and also a custom GPIO pin layout which can be defined by the user in the Custom Board Layout section. If a custom GPIO pin layout is to be used, then following entry must have the comment characters (preceding ‘//’) removed:

//#define AR488_CUSTOM

Otherwise, the comment characters should remain in place which has the effect of disabling the definition by designating it as a comment. The compiler ignores comment statements. Following this is an #ifdef statement containing several sections preceded by an #elif keyword. Each of these is followed by a token that corresponds to known Arduino definitions for microprocessor types. The structure looks like this:

/*
 * Configure the appropriate board/layout section
 * below as required
 */
#ifdef AR488_CUSTOM
…
#elif __AVR_Atmega328P__
…
#elif __AVR_Atmega32U4__
...
#elif __AVR_Atmega2560__
…
#endif  // Board/layout selection

When the custom layout is selected, all other layouts are ignored. If the custom layout is not selected, then the section corresponding to the automatically detected Arduino microprocessor will apply.  Each section contains a definition referencing one or more pre-defined board layouts as well as serial port definitions corresponding to the features of specific boards. For example here are the definitions for boards based on the 328p microprocessor which are found within the  __AVR_Atmega328P__ section of the #ifdef statement:
  
/*** UNO and NANO boards ***/
#elif __AVR_ATmega328P__
  /* Board/layout selection */
  #define AR488_UNO
  //#define AR488_NANO

The section contains definitions for two boards, namely the Uno and the Nano. Only ONE of these should be selected by removing the preceding comment characters:

#define AR488_UNO
//#define AR488_NANO

The default entry is AR488_UNO, which selects the pre-defined template for the Arduino UNO board in AR488_Hardware.h. Selecting AR488_NANO will select the pre-defined template for the Nano board. In order to compile the sketch for the selected board, in addition to selecting the template in Config.h, the correct board must be selected in the Board Manager within the Arduino IDE (see Tools | Board: ).

It is important to make sure that the correct board is selected in the Arduino IDE Boards Manager (Tools => Board) otherwise the sketch will not compile correctly.


Serial Port Configuration

Hardware Serial Ports

The firmware implements separate ports for data flow and debug messages. These can be enabled activating or de-activating the DATAPORT_ENABLE and DEBUG_ENABLE flags by adding or removing the preceding comment ‘//’ character sequence. In order to receive data from instruments and responses to commands, DATAPORT_ENABLE must be defined, otherwise the port will be disabled and there will be no output. It is not recommended to comment this flag out.

Here is an example of the serial port configuration section for the data port:

/***** Communication port *****/
#define DATAPORT_ENABLE
#ifdef DATAPORT_ENABLE
  // Serial port device
  #define AR_SERIAL_PORT Serial
  // #define AR_SERIAL_SWPORT
  // Set port operating speed
  #define AR_SERIAL_SPEED 115200
  // Enable Bluetooth (HC05) module?
  //#define AR_SERIAL_BT_ENABLE 12        // HC05 enable pin
  //#define AR_SERIAL_BT_NAME "AR488-BT"  // Bluetooth device name
  //#define AR_SERIAL_BT_CODE "488488"    // Bluetooth pairing code
#endif

AR_SERIAL_PORT specifies the port name to use.

AR_SERIAL_SPEED specifies the baud rate to use.

On most interfaces the primary serial interface is called Serial, however interfaces come in various flavours. Boards such as the UNO, Nano and Mega2560 implement a hardware UART chip. The primary port on boards that are based on the 32u4 microcontroller, such as Micro Pro and Leonardo, is implemented in firmware and called a CDC port. In addition, these boards have a hardware port called Serial1 implemented on the Rx/Tx pins.

The Mega 2560 has 4 hardware serial ports so either of ‘Serial’, ‘Serial1’, ‘Serial2’ or ‘Serial3’ should be selected. Most likely the default port named Serial will be used although other options are possible if required. However, please note that the default GPIO pin layout for the Mega 2560 board (AR488_MEGA2560_D) uses the pins assigned to Serial2 for other purposes, so this cannot be used as a serial port when that particular layout definition is in use. However, it can be used with the E1 and E2 definitions.

Since the format for serial port names is standard for both hardware and CDC ports, the Arduino handles this automatically behind the scenes.


Software Serial Library

A serial port can also be implemented using a library called SoftwareSerial which allows a pair of arbitrary GPIO pins to be used to run a serial port. The AR488 supports this option, although ports implemented using this library have a practical speed limitation of 57600 baud. Ports implemented using the SoftwareSerial library need additional configuration options to be specified.

To define a SoftwareSerial port, the entry:

#define AR_SERIAL_PORT Serial

Needs to be commented out. Instead the line:

// #define AR_SERIAL_SWPORT

Needs to be uncommented by removing the preceding ‘//‘.
The SoftwareSerial port section then needs to be configured by specifying the RX and TX pins as shown in the example below:

#if defined(AR_SERIAL_TYPE_SW) || defined(DB_SERIAL_TYPE_SW)
  #define SW_SERIAL_RX_PIN 11
  #define SW_SERIAL_TX_PIN 12
#endif

It should be noted only ONE SoftwareSerial port can be set per board, and only ONE serial port can be enabled in within the data port section.


Enabling Bluetooth Support

The AR488 firmware supports Bluetooth using the HC05 module. Since communication between the Arduino and the HC05 module is via serial, it is important that a serial port is configured as indicated above first.

Once that is done, Bluetooth can be enabled by un-commenting and configuring the following 3 lines:

  //#define AR_SERIAL_BT_ENABLE 12        // HC05 enable pin
  //#define AR_SERIAL_BT_NAME "AR488-BT"  // Bluetooth device name
  //#define AR_SERIAL_BT_CODE "488488"    // Bluetooth pairing code

AR_SERIAL_BT_ENABLE sets the GPIO pin that is connected to the EN(able) pin on the HC05.

AR_SERIAL_BT_NAME sets the device name that is broadcast by the HC05.

AR_SERIAL_BT_CODE sets the Bluetooth pairing code.

More detailed information on pairing and setting up in Windows and Linux can be found in the Bluetooth section.


Configuring the Debug Serial Port

The Debug port is configured in a similar way to the data port. It can be set to the same port as the data port, or to a separate one, allowing debug messages to be sent to a separate interface. Here is an example of the configuration:

//#define DEBUG_ENABLE
#ifdef DEBUG_ENABLE
  // Serial port device
  // #define DB_SERIAL_PORT Serial
  #define DB_SERIAL_SWPORT
  // Set port operating speed
  #define DB_SERIAL_SPEED 57600
#endif

DEBUG_ENABLE enabled or disables the debug port.

DB_SERIAL_PORT sets the port name. 

DB_SERIAL_SWPORT alternatively sets a SoftwareSerial port. The Tx and Rx pins need to be set in the SoftwareSerial port configuration section. Only ONE SoftwareSerial port can be set per board. 

DB_SERIAL_SPEED sets the baud rate for the port.

To enable this feature, first uncomment #define DEBUG_ENABLE. Set the serial port to the port that will receive the debug messages and configure the baud rate. If using SoftwareSerial, comment out DB_SERIAL_PORT and un-comment DB_SERIAL_SWPORT instead. Next, configure the GPIO pins to be used, for example:

#if defined(AR_SERIAL_SWPORT) || defined(DB_SERIAL_SWPORT)
  #define SW_SERIAL_RX_PIN 50
  #define SW_SERIAL_TX_PIN 51
#endif

The above example will configure a SoftwareSerial port at 57600 baud on GPIO pins 50 and 51. Please note that the maximum advisable speed for a SoftwareSerial port is 57600 baud.

The next step is to select the debug message you require to view. Selectively enabling debug levels can be helpful when trying to diagnose a problem. They should not be required or left enabled for normal running of the interface, but only enabled when required for debugging. One or more of the following can be enabled by removing the preceding // comment characters:

  // Main module
  //#define DEBUG_SERIAL_INPUT    // serialIn_h(), parseInput_h()
  //#define DEBUG_CMD_PARSER      // getCmd()
  //#define DEBUG_SEND_TO_INSTR   // sendToInstrument();
  //#define DEBUG_SPOLL           // spoll_h()
  //#define DEBUG_DEVICE_ATN      // attnRequired()
  //#define DEBUG_IDFUNC          // ID command

  // AR488_GPIBbus module
  //#define DEBUG_GPIBbus_RECEIVE // GPIBbus::receiveData(), GPIBbus::readByte()
  //#define DEBUG_GPIBbus_SEND    // GPIBbus::sendData()
  //#define DEBUG_GPIBbus_CONTROL // GPIBbus::setControls() 
  //#define DEBUG_GPIB_COMMANDS   // GPIBbus::sendCDC(), GPIBbus::sendLLO(), GPIBbus::sendLOC(), GPIBbus::sendGTL(), GPIBbus::sendMSA() 
  //#define DEBUG_GPIB_ADDRESSING // GPIBbus::sendMA(), GPIBbus::sendMLA(), GPIBbus::sendUNT(), GPIBbus::sendUNL() 
  //#define DEBUG_GPIB_DEVICE     // GPIBbus::unAddressDevice(), GPIBbus::addressDevice
  
  // GPIB layout module
  //#define DEBUG_LAYOUTS

  // EEPROM module
  //#define DEBUG_EEPROM          // EEPROM

  // AR488 Bluetooth module
  //#define DEBUG_BLUETOOTH       // bluetooth

Provided that ENABLE_DEBUG has been set and one of the above options has been selected, debug messages will be sent to the configured debug serial port. This can be the same port as the data port or, where the board provides additional serial ports or where sufficient GPIO pins are available to use SoftwareSerial, this can be an alternative serial port. The advantage of sending debug messages to another port is that they will not interfere with normal interface communications. Debug messages can be viewed on the alternative ‘debug’ port while normal interface operations are in progress on the communications port. 

Debug messages do not include messages shown when verbose mode is enabled with the
++verbose command. When the interface is being directly controlled by another program, verbose mode should be turned off otherwise verbose messages may interfere with normal operations.


Serial Handling in Applications and Scripts

When working with programs and scripts (e.g. Python), it should be bourne in mind that the Arduino is only 64 bytes in size. Due to the memory constraints of the Arduino, the additional processing buffer provided by the AR488 program is also limited to only 128 bytes. The UART ICs on some boards provide no handshaking between the PC and the Arduino serial port. Although the Arduino can keep up pretty well, the serial input buffer can easily overflow with loss of characters if too much data is passed too quickly. This means that a bit of trial and error may be required when working with scripts to establish whether and how much delay is required between commands. A short delay may sometimes be needed to avoid a buffer overflow. The amount of delay will depend on factors such as the interface hardware being used, the time taken for the instrument to respond, as well as the GPIB speed of the instrument being addressed.


Macro Support

Macros in this context are short sequences of commands that can be used to accomplish a particular task. Controlling an instrument usually requires sequences of commands to be sent to the device to configure it, or to perform a particular task. Sometimes such sequences are performed frequently or repetitively. In those circumstances, it may be more efficient to pre-program the required sequence and then execute it when required using a single command.

The AR488 supports a macro feature which allows user programmed command sequences to be run when the interface starts up, as well as up to 9 user defined command sequences to be executed at runtime.

Macros must be programmed before the sketch is compiled and uploaded to the interface. Macros can be added to the designated AR488 MACROS SECTION in the AR488_Config.h file. Both interface ++ commands and direct instrument commands can be included in macros. Programming specific instruments is beyond the scope of this manual as commands will be specific to each instrument or implemented according to the manufacturers choice of programming language or protocol. However, in general, in order to create macros, a few simple rules will need to be followed.

Firstly, macros need to be enabled. In the AR488_Config.h file there are two definitions under the heading ‘Enable Macros’:

#define USE_MACROS    // Enable the macro feature
#define RUN_STARTUP   // Run MACRO_0 (the startup macro)

The #define USE_MACROS construct enables or disables the macro feature. When this line is commented out by preceding it with ‘//’ then macros are disabled. Removing the preceding ‘//’ will enable the macro feature.

The #define RUN_STARTUP statement controls whether the start-up macro will run when the interface is powered up or re-started. The start-up macro is designated MACRO_0 and if #define RUN_STARTUP is enabled, this macro will run when the interface is powered on or reset.

When #define USE_MACROS is disabled, then the start-up macro will not be activated when the interface is powered up or reset and none of the user macros (1-9) will be available at runtime. 

When enabled, MACRO_0 will run when the interface is powered up or reset but only if #define RUN_STARTUP is also enabled. The user macros (1-9) will always be available and can be executed by the user at runtime by using the ++macro command. For more information please see the         ++macro command heading in the Command Reference.

The start-up macro can be used in addition to the interface settings that can be saved using the ++savecfg command, to not only to set up the interface, but also to initialise and configure the instrument for a specific function. In this way, instrument commands that select function, range and other control features can be sent automatically as the interface starts up.

Unless steps have been taken to disable the automatic reset that occurs when a USB serial connection is opened to the interface, the start-up macro will run every time that a serial connection is initiated to the interface. On the other hand, disabling reset prevents the Arduino from being programmed via USB, so is not advised unless the intention is to program the Arduino using a suitable AVR programmer. 

In the AR488_Config.h file,  sketch, below the help information there is a section that starts:

/********************************/
/***** AR488 MACROS SECTION *****/
/***** vvvvvvvvvvvvvvvvvvvv *****/
#ifdef USE_MACROS

Macros are defined here. The first macro is the startup macro, an example of which might be defined as follows:

#define MACRO_0 "\
++addr 9\n\
++auto 2\n\
*RST\n\
:func 'volt:ac'
"
/* End of MACRO_0 (Startup macro)*/

Note that the macro code itself, is shown in bold, and has been inserted immediately after the #define MACRO_0 line and before the ending comment:

#define MACRO_0 “\
macro
“
/*<-End of startup macro*/. 

All macro commands comprising the macro must be placed after the ‘\’ on the first line and before the final quote on the line before the ending comment. Nothing outside of these lines, including the quote marks and the ‘\’ and after the macro name should be modified. The final quote mark can be appended to the last command in the sequence if preferred. It is shown here on a separate line for clarity. Everything between the two quote marks is a string of characters and must be delimited. The ‘\’ character indicate to the pre-processor that the string continues on the next line. Each command ends with ‘\n’ which is the newline terminator and serves to delimit each command. The actual sequence shown above is therefore comprised of 4 commands, each command ending with ‘\n’ and then a ‘\’ to indicate that the next command is to follow on the next line. Try to avoid leaving or including any unnecessary spaces.

Each of these commands is either a standard AR488 interface command found in the command reference, or an instrument specific command. All AR488 interface Prologix style commands begin with ++ so the first two commands set the GPIB address to 7 and auto to 1. The next two commands are direct instrument commands using the SCPI protocol, the first of which resets the instrument and the second selects the instrument AC voltage function.

As shown, each command must be terminated with a ‘\n’ (newline) or ‘\r’ (carriage return) delimiter character.

User defined macros that can be run using the ++macro command follow next, and have a similar format, e.g:

#define MACRO_2 "\

"
/*<-End of macro 2*/

Once again, the required command sequence must be placed between the two quotes and after the first ‘/’ and be terminated with a ‘\n’ or ‘\r’ delimiter.  Each line must be wrapped with ‘\’. 

There is a slightly shorter method of defining a macro by placing all commands on a single line. For example this:

#define MACRO_1 "++addr 7\n++auto 1\n*RST\n:func 'volt:ac'"

Is exactly the same as this:

#define MACRO_1 "\
++addr 7\n\
++auto 1\n\
*RST\n\
:func 'volt:ac'\
"

The first definition is more condensed and requires no line wrap characters, but it is perhaps easier to see what is going on in the latter example. Either will function just the same and take up the same amount of memory.

The macro definition area provided in the sketch ends with:

#endif
/***** ^^^^^^^^^^^^^^^^^^^^ *****/
/***** AR488 MACROS SECTION *****/
/********************************/

Anything outside of this section does not relate to macros.

Provided that the commands have been specified correctly and the syntax is correct, the sketch should compile and can be uploaded to the Arduino. The start-up macro will run as soon as the upload is completed so the instrument should respond immediately. Please be aware that, unless serial reset has been disabled, it will run again when a USB serial connection is made to the interface. The instrument will probably respond and reconfigure itself again.

Please note that, although AR488 interface ++ commands are verified by the interface, and will respond accordingly, there is no sanity checking by the interface of any direct instrument commands. These command sequences are sent directly to the instrument, which should respond as though the command sequence were typed directly into the terminal or sent from a suitable instrument control program. Please consult the instrument user manual for information about the behaviour expected in response to instrument commands.

Macro sequences can include any number delimiter separated of commands, but any individual command sequence should not exceed 126 characters. This may be particularly relevant to SCPI commands which can be composed of multiple instructions separated by colons.


SN7516x GPIB Transceiver Support

Support for the SN75160 and SN75161 GPIB transceiver integrated circuits can be enabled by uncommenting the following line:

//#define SN7516X

The pins used to control the ICs are defined in the section that follows:

#ifdef SN7516X
  #define SN7516X_TE 6
//  #define SN75161_DC 13
#endif


Specify the pin to be used for the SN7516X_TE signal. The above example shows pin 6 being used and this is connected to the talk-enable (TE) pin on both ICs. The SN75161 handles the GPIB control signals and in addition to the TE pin, also has a direction-control (DC) pin. This is used to determine controller or device mode operation. A GPIO pin can be assigned to drive this pin, in which case the SN75151_DC definition shown above should be uncommented and an appropriate GPIO pin number assigned.

Alternatively, since the REN signal is asserted in controller mode and un-asserted in device mode, this signal can be used to drive the DC pin of the SN75161. In this case, the SN75161_DC definition should remain commented out and the GPIO pin assigned to the REN signal should be connected to both DC and REN on the SN75161 IC. There is one small caveat when using this configuration. The custom  ++REN command, which is used to turn the REN line on and off, cannot be used and will just return:

Unavailable.

If a separate GPIO pin is used to control DC then the ++REN command will return the status of REN as usual. (See ++REN in the Custom Comands section of the Command Reference).


Custom Board Layout Section

The custom board layout section in the Config.h file can be used to create a custom pin layout for the AR488. This can be helpful for non-Arduino boards and where an adjustment to the layout is required in order to accommodate additional hardware. By default, the definition implements the Uno layout:

#define DIO1  A0  /* GPIB 1  */
#define DIO2  A1  /* GPIB 2  */
#define DIO3  A2  /* GPIB 3  */
#define DIO4  A3  /* GPIB 4  */
#define DIO5  A4  /* GPIB 13 */
#define DIO6  A5  /* GPIB 14 */
#define DIO7  4   /* GPIB 15 */
#define DIO8  5   /* GPIB 16 */

#define IFC   8   /* GPIB 9  */
#define NDAC  9   /* [GPIB 8](https://github.com/Twilight-Logic/AR488/wiki/AR488-GPIB-Controller/_edit#__RefHeading___Toc15031_900281167)  */
#define NRFD  10  /* GPIB 7  */
#define DAV   11  /* GPIB 6  */
#define EOI   12  /* GPIB 5  */

#define SRQ   2   /* GPIB 10 */
#define REN   3   /* GPIB 17 */
#define ATN   7   /* GPIB 11 */

To make use of a custom layout, AR488_CUSTOM must be selected from the list of boards at the beginning of the Config.h file and the pin numbers/designations in the centre column (shown in bold) should be configured as required.

Please note that on some MCU boards, a number of GPIO pins may not be available as inputs and/or outputs despite a pad or connector being present. Please check the board documentation. Sometimes such information is revealed only in online forum discussions or blogs.

When AR488_CUSTOM is defined, interrupts cannot be used to detect pin states and therefore USE_INTERRUPTS will not be defined and interrupts will not be activated. Pin states will be checked on every iteration of void loop() instead.


Building an AR488 GPIB Interface

Overview

Construction of an Arduino GPIB interface is relatively straightforward and requires a supported single Arduino board, a length of cable that is at minimum 16-way and preferably screened, and an IEEE488 connector. An old GPIB cable could be re-purposed by removing one end, or an old parallel printer cable could be used, in which case a separate 24-way IEEE488 connector will need to be purchased.

New GPIB/IEEE488 cables are expensive. Cheaper cables can be found from various sellers on eBay. Connectors can be found by searching for ‘Centronics 24’ rather than ‘IEEE488’ or ‘GPIB’. In the UK, RS Components sell these as part number 239-1207, for £2.86. They can also be found on eBay. Old parallel printer cables can still be found on charity/thrift shops or on market stalls.

For connection details and wiring diagrams for specific boards, please see:

 	Appendix A – Uno and Nano (also Logic Green LGT8F328P)
 	Appendix B – Mega 2560
 	Appendix C – Micro 32u4

Ideally, in a GPIB cable, ground pins 18, 19, 20, 21, 22, 23 should be connected to a ground wire that forms a twisted pair with the DAV, NRFD, NDAC, IFC, SRQ and ATN control wires, and a shielded twisted pair cable with sufficient multiple pairs would be required. However, if such a cable is not available, then linking them together and connecting them to GND on the Arduino side should suffice, especially if sufficient numbers of conductors are not available.

Further information can be found by following the links below:

Additional GPIB pinout information - Link 1
Additional GPIB pinout information - Link 2

Once the cable has been completed, the sketch should then be downloaded to the Arduino board and the interface should be ready to test.

In order to provide multi-platform compatibility, the AR488 firmware sketch is modular and comes in several files:


Filename:
Purpose:
AR488.ino
This is the main AR488 firmware sketch
AR488_Config.h
This is the configuration file. All configuration options are set here.
AR488_ComPorts.h
Communication ports header file
AR488_ComPorts.cpp
Communication ports implementation
AR488_Eeprom.h
EEPROM functions header file
AR488_Eeprom.cpp
EEPROM functions implementation
AR488_GPIBbus.h
GPIB functions header file
AR488_GPIBbus.cpp
GPIB functions implementation
AR488_Layouts.h
Board layout header file
AR488_Layouts.cpp
Board layout functions implementation

The firmware is supplied in a ZIP file. Download and unpack all files into a directory called AR488. Load the main sketch, AR488.ino into the Arduino IDE. All the other files should be automatically loaded by the IDE into separate tabs. Edit the AR488_Config.h file as required and save. Then select the correct board from the list of boards within the Arduino IDE, Tools | Board menu option and compile and upload the sketch.


An example of a completed Arduino GPIB adapter

The following section details further hardware tweaks that may be required to make the board work correctly with specific GPIB software.



Multiple Arduino Interfaces on the Bus

The AR488 can be used in both controller mode and device mode and only ONE controller can be active at any one time.  When there is just one Arduino controller on the bus controlling one or more instruments, this does not present a problem, provided that the Arduino is operating within its current handling limits.

However, it is possible to have one AR488 operating as a controller and another as a device simultaneously on the bus along with other instruments. However, without any additional buffering (see the following section: SN7516x GPIB transceiver integrated circuits), problems can arise when two or more Arduino interfaces are connected to the GPIB bus and one of them is powered down. Such problems are manifest by instruments failing to respond to the ++read or other commands, failing to respond to direct instrument commands, or other erratic bus communication problems.

The reason for this is because when powered down, Arduino control pins do not present with a high impedance. In a powered down state, voltages present on the various signal and data lines are passed via protection diodes internal to the ATMega processor, to the +VCC rail on the powered down interface. This then causes all pins on the unpowered Arduino to effectively go HIGH. Furthermore, enough power may be present on the +VCC rail to at least partially power the processor, which, even if it does manage to operate, may do so in an unpredictable manner and the result of this may be that the interface does not function correctly with other equipment on the GPIB bus. This is a parasitic power phenomenon that is not specific to Arduino microcontrollers only, but can affect various other devices also. Further information regarding this phenomenon can be found here:

https://www.eevblog.com/forum/blog/eevblog-831-power-a-micro-with-no-power-pin!/

Consequently, unpowered Arduino devices may adversely affect other devices on the GPIB bus. It is therefore essential to either keep Arduino devices powered on, or else physically disconnected from the bus. This is NOT an issue when there is just ONE Arduino-based GPIB controller remotely controlling instruments on a bus. Nevertheless, other than when a sole Arduino is operating as a controller, it is not recommended to leave unpowered Arduino’s connected to the bus.


SN7516x GPIB Transceiver Integrated Circuits

The AR488 firmware supports SN75160 and SN75161 GPIB transceiver integrated circuits. These ICs provide a buffer between the Arduino and the GPIB bus and allow the full 48mA drive current for a GPIB device. In addition, when powered down, these devices present a high impedance to the GPIB bus so that the connected device does not interfere with the operation of the bus. This solves the ‘parasitic power’ problem that ocurrs when using Arduinos connected directly without buffering to the the GPIB bus and means that theinterface can be safely powered down without affecting communication on the GPIB bus.


In order to use these GPIB transceiver ICs, at least one SN75160 and one SN75161 will be required and a separate daughterboard will have to be built. The SN75160 provides 3-state outputs for the data bus, whereas the SN75161 provides similar isolation for the GPIB control signals. Connection details can be found in Appendix A, which details connections for the Uno board. A similar approach can be used for any other board using available GPIO pins.

Operation of the SN75160 is simple. The Arduino outputs are connected to the ‘Terminal I/O ports’ side of the IC and the GPIB bus DIO lines to the ‘GPIB I/O ports side. The PE pin should be connected to VCC in order to provide 3-state output. The TE (talk-enable) pin is connected to a GPIO pin on the Arduino. The GPIO pin is defined in Config.h. For further details see the Configuration section.

The operation of the SN75161 is a little more complex as part of the IC is controlled by the TE pin, but also by the DC (direction-control) pin. The TE pin is connected to the same GPIO pin as the 75160 TE pin. The DC pin needs to be driven separately. This can be achieved by connecting DC to a seperate GPIO pin which can also be defined in Config.h. Alternatively, it can be controlled by the REN signal. The REN signal is asserted (LOW) in controller mode and un-asserted (HIGH) in device mode which conveniently corresponds to the drive signal required for DC to switch between controller and device mode. When REN is being used to control DC, it cannot be turned off as this would switch the IC into device mode and communication would fail. For this reason, the ++REN command is not available in this configuration (see ++REN in the Custom Commands section for details on the behaviour of this command).

The SN75162 IC differs from the SN75161 in that the REN and IFC signals are independently controlled. The input required is the inverse of the DC signal. Conceivably a separate GPIO pin could be used to drive the SC pin of the SN75162 but this is currently untested and unsupported. Alternatively some means of hardware inversion could be devised and the pin connected to DC, but in this case, experiment at your own risk.


Arduino Brownout Detection Setting

The first three bits of the Arduino extended fuse determine the brownout detection (BOD) setting. BOD will hold the processor in the reset state when the power rail voltage falls below a specific threshold. There are three threshold levels that can be set depending on the bits that is set.

On the boards that were used for development, the default setting of the Extended Fuse seems to be FD, which means that the last three bits will be 101 and therefore that the BOD level is set to BODLEVEL1.

It has been reported that when BOD is disabled (e.g. fuse set to FF) and the Arduino signal pins are connected to power, that under some circumstances the Arduino flash memory can get corrupted and the sketch will have to be downloaded again. It is therefore inadvisable to disable BOD on an Arduino being used as a GPIB interface.


Arduino BOD settings are as follows:

BOD Level:
Bit setting
Threshold
DISABLED
111
BOD disabled
BODLEVEL0
110
1.7 – 2.0v (avg 1.8v)
BODLEVEL1
101
2.5 – 2.9v (avg 2.7v)
BODLEVEL2
100
4.1 – 4.5v (avg 4.3v)

 To check the extended fuse setting, the following AVRDUDE command line can be used:

UNO/NANO:
avrdude -P /dev/ttyACM0 -b 19200 -c usbasp -p m328p -v

MEGA 2560:
avrdude -P /dev/ttyACM0 -b 115200 -c usbasp -p m2560 -v

MEGA 32u4:
avrdude -P /dev/ttyACM0 -b 115200 -c usbasp -p m32u4 -v

The ATMega328p part can be specified as -p m328p or -p atmega328p. The Mega 2560 and Mega 32u4 can also be specified using either convention. If your Arduino has a 328pb processor IC, then this will have a different signature to the 328p and the -p parameter needs to be specified as -p m328pb or -p atmega328pb.





USB-to-Serial UART ICs and Handshaking

Most Arduino boards have a serial ports. Some, like the Mega 2560 even have multiple serial ports. In order to communicate over USB with a PC, most boards will also have a Universal Asynchronous Receiver Transmitter (UART) chip to implement the Serial to USB connection. The chip manages the serial transmission of data as well as handshaking between device.

Handshaking is a process for signalling between devices to indicate when they are ready to receive or send. It prevents data from being lost by one device still trying to send while the other is not yet ready to receive. It also provides a means to ensure that buffers are managed so that they are not overrun. Most commonly when computer programs want to communicate over a serial port, they will make use of two signals – Clear-to-Send (CLS) and Ready-to-Send (RTS). Programs will assert RTS to indicate that they are ready to send and then check the CTS response to confirm that the interface is ready to accept data before sending anything. As soon as CTS is de-asserted, the program will stop sending.

Not all UART chips and boards are implemented equally and some do not provide handshaking at all. While handshaking may not be a problem when only a few bytes of data are being sent, it can become an issue where larger volumes of data need to be sent to or from the Arduino over the  USB-to-serial connection. The serial buffer on most MCU boards is very small. On the Uno, Nano and Leonardo, it is only 64 bytes in size. As can be appreciated, without any mechanism to control the data throughput, it is likely that this buffer will overflow very quickly. The result is likely to be  data loss. The transmission of data then becomes incomplete and garbled.

From the perspective of a desktop computer or laptop operating system it may look like the connection is being made to a serial port, in actuality this device is implemented as a virtual serial port running over a USB connection, with the UART chip on the Arduino handling the incoming connection. By default, many clone Arduino boards do not implement a method to control data flow. Because of this, when sending a larger volume of data such as a file, the computer will keep on sending data to the Arduino regardless of whether the MCU can accept it or not. If the MCU cannot accept the data, it is simply lost. This problem can be further compounded when data has to be then sent onward from the MCU. For example, if the Arduino were sending to a plotter, the MCU may need to wait for the plotter to process the information already in its buffer before sending it further data. However, it has no way of signalling the serial port to halt transmission until the plotter is ready. Once again, data loss results because the computer will continue sending regardless.

A method to control the flow of data at the serial port is therefore essential. This can be implemented in hardware or in software. One common hardware approach to serial flow control is to use a pair of additional wires or signals to transmit Request to Send (RTS) and Clear to Send (CTS) signals which are defined in the RS232 protocol. UART chips often implement these signals and present them to the PC virtually as part of the virtual serial port implementation.

Alternatively, a software method known as XON/XOFF can be used. XON/XOFF flow control. XON/XOFF does not require additional wires but uses ASCII characters DC1 (decimal 17, hex 0x11) to resume transmission and DC3 (decimal 19, hex 0x13) to pause transmission. This can work fine for text data which does not include those special characters, but might be a problem when transmitting binary data. This is because binary data can include any byte of a value between 0 and 255, which would  include the characters just mentioned. For this reason, XON/XOFF can only reliably be used when sending text data. The advantage of the hardware RTS/CTS method is that it can be used with both text and binary data. Whichever method is used, each party on the serial line can exchange signals to pause and restart the transmission. This is known as a handshaking protocol. For this reason, XON/XOFF is very rarely used nowdays.

When serial is implemented over USB, no additional wires are used as the serial port is implemented virtually over the USB protocol, however in order to use RST/CTS signals, these signals must be accessible somewhere. Unfortunately, by default, many alternative Arduino boards do not support serial handshaking using RTS/CTS signalling by default. Commonly used clone boards have on board a serial UART IC such as the CH340 or the Holtek HT42B534 which exposes the RTS and CTS pins, but these pins are usually not connected anywhere. It is, of course possible that the CH340G could be connected to GPIO pins in order to list16 pten to the RTS signal from the remote computer and send it a CTS signal. On the Holtek chip, the CTS pin does not appear to be functional and remains asserted continuously.

It is also possible to obtain a USB-to-Serial breakout boards, for example, the most common one of these is the FT232RL USB2.0 to TTL Serial Adapter breakout board, but there are others such as one based on the CP2102 or Prolific UART chips.

While serial communications are problematic when using the CH340 or the Holtek HT42B534 chips, they generally work well with FTDI, CP2102 and Prolific chips.

Thankfully Holtek chips are not found very often, but they might be present on some Logic Green LGT8F328P boards. While the GPIB interface will run on the LGTF328P board, serial handshaking is not possible with the Holtek UART chip.


CH340G Serial UART

The CH340G chipset present in many Arduino compatible boards does not respond with the CTS signal. There appear to be two possible workarounds, one of which requires very good soldering skills. The RTS and CTS signals are exposed via pins 14 and 9 respectively on the CH340G chip. While pin 9 connects to an easily accessible pad for soldering, pin 14 is not connected to anywhere and because it is very small, attaching a wire to it is rather tricky. For this reason, workaround 2 is easier to implement. Disclaimer: please proceed only if you are confident in your soldering skills. I take no responsibility for damaged Arduino boards so if in doubt, ask a qualified or skilled person for assistance.


Workaround 1

The workaround requires that pin 14 be connected to pin 9 on the CH340G chip. When RTS is asserted by the host over USB, the signal is passed to the RTS output on pin 14 of the CH340G. This signal would ordinarily be passed to a serial hardware device which would respond by sending a response to the CTS input on pin 9 of the the CH340G to indicate that it is ready to send. The workaround passes this signal back to the CTS input via the link so that a CTS response will always be echoed back to the host over USB. While this does not provide proper RTS/CTS handshaking, it does allow the interface to respond with a CTS signal and, in turn, the host to be able to accept responses to the commands sent to the interface, even when RTS/CTS handshaking is used.

Workaround 2

Pin 9 of the CH340G needs to be connected to GND. This will keep CTS signal asserted on the Arduino at all times, so again, proper handshaking is not provided. Simply solder a short wire to the pad and connect to a convenient ground point.

A big thanks goes to Hartmut Päsler, who is currently looking after the EZGPIB program, for informing me that the CH340G exposes the RTS/CTS signals via pins and that it might be possible to make use of these pins to devise a solution.


FTDI UART (FT232RL)

Arduino boards that contain the ATMEGA MEGA 16u2 chip are recognized as FTDI serial devices. The functionality provided by the FTDI chip is embedded within this 16u2 chip. This chip does not expose the RTS/CTS signals so the CH340 style modification is not possible nor is actually required in order for it to be able to work with the KE5FX toolkit. An Arduino board running with the 16U2 chip running AR488 will work fine with the KE5FX GPIB toolkit, but for some reason.

For some reason, Arduino boards running the 16u2 chip are not recognized by the EZGPIB program.


CP2102 UART

Boards such as the ESP32 that have the CP2102 chip on board should work fine over USB, although, of course, it would no doubt be desirable to operate over WiFi.



AR488 Bluetooth Support

The HC05 and HC06 Modules

Bluetooth is a common short range wireless connection technology for connecting devices and sending data. Bluetooth devices can typically communicate over distances not exceeding 10 metres, although some devices can communicate over greater distances. In order to communicate with each other, Bluetooth devices must be paired. Once paired, the device facilities can be discovered and a connection established.

Bluetooth transceiver modules such as the HC05 and HC06 can be connected to an Arduino quite easily and manually configured to provide a wireless connection in place of the USB cable. These boards come as either the transceiver board itself with soldered edge connectors only and requiring a DC 3.3V supply, or,   mounted on an “adapter” or “breakout” board (as shown opposite) with external pin connectors at one end and which can be supplied directly with 5V. 

The AR488 supports auto-configuration of the HC05 Bluetooth breakout board for Arduino. This board can be just connected to the serial port of the Arduino and the configuration set in AR488_Config.h file. The HC05 board will be then configured automatically on start-up. Ideally the board would be connected to the RX and TX pins of a second serial port, e.g. Serial1 on the 32u4 or Serial1/Serial3 on the Mega 2560.  The HC06 module does not support master mode, so auto-configuration is not possible with the HC06. However, either the HC05 and HC06 breakout boards or modules can be configured manually if required and used with the AR488.
The HC05 and HC06 modules have a very similar appearance, but the HC05 can be identified by the fact that it has six pins, while the HC06 has only four.  There is no EN or STATUS pin on the HC06.

Unlike most Arduino boards, which are supplied with 5V DC as is common to all USB devices, the HC05 module requires a 3.3V supply. The “adapter” or “breakout” board provides a 3.3V regulator for this purpose so it can be supplied with 5V, however, the serial input and output as well as the enable pin still operate at a 3.3V signalling level as indicated by the ‘LEVEL:3.3V’ marked on the board. Applying 5V to these pins can damage the module and while some tutorials do show these connected directly to the RX/TX pins on the Arduino, this is not recommended and ideally, a level shifter should be used. This can be made quite easily but ready made boards such as the one shown opposite can also be purchased. Such boards usually have 4 “channels” (HV1-HV4 and corresponding LV1-LV4) which is sufficient for our purposes. There are 4 transistors across the centre and 6 soldered connectors along each edge. They board is usually supplied with a row of pins which can be soldered to the connectors if required or wires can be soldered to the board directly. The HV side is connected to the Arduino and the LV side to the HC05.

The level shifter board is easily supplied from the 5V and 3.3V pins on the Arduino with the 5V pin connected to HV and 3.3V pin connected to LV. The GND connector must be connected to the Arduino GND pin as well as the HC05 GND pin. Either one or both GND connectors on the level shifter can be used as they are linked together. The Arduino TX, RX and enable pin connections are made to one of the HV side channels and connections to the HC05 Bluetooth board are made to the corresponding LV side channel. It does not matter which actual channel numbers are used for which function so long as TX on the Arduino connects with RX on the HC05, RX on the Arduino to the TX on the HC05 and EN on the HC05 connects to the GPIO pin configured for this purpose on the Arduino, all connections being made via correspondingly numbered HV/LV channel on the level shifter.

The HC05 breakout board requires 5 connections in total including 5V DC power to VCC, GND, TXD, RXD and EN or “Enable” that enables the Arduino master mode required for configuration. In the example shown below, the EN pin is connected via the level shifter to pin 6 on the Uno, but any spare Arduino GPIO pin can be used. The pin marked STATE is left disconnected.
Factory set serial communication speeds also seem to vary and while some modules operate at 38400 baud, others seem to require a 9600 baud connection. The AR488 Bluetooth module will automatically detect the default speed and set it to the configured speed.

The Bluetooth HC05 transceiver breakout board requires three channels. The diagram below is an example of how an Arduino Uno might be wired to the HC05 module:


Diagram of the Arduino to HC05 connections

Clones of the Pro Micro board do not have a 3.3V regulator on board, so a 3.3V supply will have to be provided separately. 


Enabling Bluetooth on the AR488

The Bluetooth feature is disabled by default, but can be enabled by removing the comment characters ‘//’ preceding the definition for AR_SERIAL_BT_ENABLE within the data port configuration section within the AR488_Config.h file:

//#define AR_SERIAL_BT_ENABLE 12        // HC05 enable pin
//#define AR_SERIAL_BT_NAME "AR488-BT"  // Bluetooth device name
//#define AR_SERIAL_BT_CODE "488488"    // Bluetooth pairing code

so that it becomes:

#define AR_SERIAL_BT_ENABLE 12        // HC05 enable pin
#define AR_SERIAL_BT_NAME "AR488-BT"  // Bluetooth device name
#define AR_SERIAL_BT_CODE "488488"    // Bluetooth pairing code

This will activate the Bluetooth auto-configuration. Set the pin number to the number of the GPIO pin that will be used to control the EN pin on the HC05.
The default baud rate can be set to anything that the Arduino and the HC05 board will support. Please note that there are no double quotes around this parameter.

The default pairing device name is AR488-BT, but this can be changed to anything desired by the following line: 

#define AR_SERIAL_BT_NAME "AR488-BT"
where AR488-BT is replaced by whatever string is desired.

The default paring code is 488488, but this can be changed by modifying the number in quotes after the AR_BT_CODE keyword:

#define AR_SERIAL_BT_CODE “488488”

The code must be enclosed in double quotes and must be at least 6 digits long.


The diagram above shows a Uno wired up to a HC05 connector. It should be noted that the Uno and Nano have only one UART and the 328p has only one set of Tx/Rx pins. Since the serial protocol was designed for 1:1 connections, on these Arduino boards, USB and Bluetooth should not be used at the same time. The sketch must be uploaded to the Arduino prior to the The HC05 being connected to the Tx/Rx pins, otherwise the upload will fail. Once the sketch has been uploaded, the module can then be connected and both Arduino and HC05 module powered up. This is not a problem where an Arduino has additional serial ports available such as the 32u4 and the Mega 2560. The HC05 can be connected to a secondary port and the USB port used to program as normal.


Power-up and Detection

Once the sketch has been configured and uploaded to the board and the HC05 Bluetooth module connected up, the AR488 can be powered up. On start-up it will automatically detect the baud rate of the HC05 module and configure it. By default, the AR488 will appear as a Bluetooth device called AR488-BT, but otherwise should appear with the configured name. On Windows, it may appear as “Other device” until the screen is refreshed.

The first time that the HC05 board is used, the LED on the HC05 board will initially blink slowly for a few seconds. The internal LED on the Arduino should then blink twice to indicate that the baud rate has been successfully detected, and following that, 3 more times to indicate that configuration has been successful. A few moments after this, the LED on the HC05 should begin flashing rapidly to indicate that it has switched to slave mode and is ready for pairing.

On subsequent power-up, the LED on the HC05 board will initially blink slowly for a few seconds. The Arduino internal LED will blink twice to indicate successful auto-detection of the baud rate, and then once to indicate that the configuration has not changed.  The LED on the HC05 will then blink rapidly to indicate that it has switched to slave mode and the module is ready for pairing.
If the any of the Bluetooth configuration parameters are changed in the sketch, the AR488 will perform the auto-configuration process again. If nothing has changed, the auto-configuration process is skipped and the HC05 board just goes into slave mode.

Once paired, the LED on the HC05 board will blink twice every few seconds.


Pairing the AR488 Bluetooth Interface

Windows 10

Go to Windows Settings (the cog icon on the left of the windows menu) and select Devices:



This opens the Bluetooth & other devices dialogue:


