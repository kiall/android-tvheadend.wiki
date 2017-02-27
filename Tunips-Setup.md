TODO - Document the setup

## Misc Details:

* TVHeadend Version: 4.1-2447
* Octo DVB-S Tuner Digital Devices Max S8
* [Picons](https://github.com/picons/picons-source) for Channel Logos
* WebGrab++ for EPG data, including episode images etc

## TVHeadned Setup

TODO

## Picons Setup

TODO

## WebGrab++ Setup
WebGrab++.config.xml
```
<?xml version="1.0"?>
<settings>
  <!-- http://webgrabplus.com/node/30 -->
  <filename>/data/guide.xml</filename>
  <mode>m,n</mode>
  <postprocess run="n" grab="y">mdb</postprocess>
  <proxy>automatic</proxy>
  <user-agent>Mozilla/5.0 (compatible; MSIE 9.0; Windows NT 6.1; WOW64; Trident/5.0; yie9)</user-agent>
  <logging>off</logging>
  <retry time-out="5">4</retry>
  <skip>noskip</skip>
  <timespan>7</timespan>
  <update></update>

  <!-- http://webgrabplus.com/node/94 -->
  <channel update="i" site="tvspielfilm.de" site_id="ARD" xmltv_id="Das Erste HD">Das Erste HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ZDF" xmltv_id="ZDF HD">ZDF HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="RTL" xmltv_id="RTL HD">RTL HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="RTL2" xmltv_id="RTLII HD">RTLII HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="PRO7" xmltv_id="ProSieben HD">ProSieben HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SAT1" xmltv_id="SAT.1 HD">SAT.1 HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="K1" xmltv_id="kabel eins HD">kabel eins HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="VOX" xmltv_id="VOX HD">VOX HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SIXX" xmltv_id="SIXX HD">SIXX HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="TELE5" xmltv_id="TELE 5 HD">TELE 5 HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SUPER" xmltv_id="SUPER RTL HD">SUPER RTL HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="DISNE" xmltv_id="Disney Channel HD">Disney Channel HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="NICK" xmltv_id="NICKELODEON HD">NICKELODEON HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SAT1G" xmltv_id="SAT.1 Gold HD">SAT.1 Gold HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="PRO7M" xmltv_id="Pro7 MAXX HD">Pro7 MAXX HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="RTL-N" xmltv_id="RTLNITRO HD">RTLNITRO HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="DMAX" xmltv_id="DMAX HD">DMAX HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="TLC" xmltv_id="TLC HD">TLC HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="MTV" xmltv_id="MTV HD">MTV HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="DMC" xmltv_id="Deluxe Music HD">Deluxe Music HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="NTV" xmltv_id="n-tv HD">n-tv HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="N24" xmltv_id="N24 HD">N24 HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="EURO" xmltv_id="Eurosport 1 HD">Eurosport 1 HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SPORT" xmltv_id="SPORT1 HD">SPORT1 HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ZEE-1" xmltv_id="Zee One HD">Zee One HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="3SAT" xmltv_id="3sat HD">3sat HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ARTE" xmltv_id="arte HD">arte HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SERVU" xmltv_id="ServusTV HD Deutschland">ServusTV HD Deutschland</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ORF1" xmltv_id="ORF1 HD">ORF1 HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ORF2" xmltv_id="ORF2W HD">ORF2W HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ORF3" xmltv_id="ORF III HD">ORF III HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ORFSP" xmltv_id="ORF SPORT+ HD">ORF SPORT+ HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ATV" xmltv_id="ATV HD">ATV HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="KIKA" xmltv_id="KiKA HD">KiKA HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="TAG24" xmltv_id="tagesschau24 HD">tagesschau24 HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="PHOEN" xmltv_id="PHOENIX HD">PHOENIX HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="FES" xmltv_id="ONE HD">ONE HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="ZINFO" xmltv_id="ZDFinfo HD">ZDFinfo HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="2NEO" xmltv_id="zdf_neo HD">zdf_neo HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="BR" xmltv_id="BR Fernsehen Süd HD">BR Fernsehen Süd HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="HR" xmltv_id="hr-fernsehen HD">hr-fernsehen HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="MDR-TH" xmltv_id="MDR Thüringen HD">MDR Thüringen HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="NDR-HH" xmltv_id="NDR FS HH HD">NDR FS HH HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="RBB-B" xmltv_id="rbb Berlin HD">rbb Berlin HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SWRBW" xmltv_id="SWR BW HD">SWR BW HD</channel>
  <channel update="i" site="tvspielfilm.de" site_id="WDR-K" xmltv_id="WDR HD Köln">WDR HD Köln</channel>
  <channel update="i" site="tvspielfilm.de" site_id="SNHD" xmltv_id="Sky Sport News HD">Sky Sport News HD</channel>

</settings>
```

tvspielfilm.de.ini