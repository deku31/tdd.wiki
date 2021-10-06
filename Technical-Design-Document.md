<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">
</head>

<body lang=EN-US link="#0563C1" vlink="#954F72">

<div class=WordSection1>

<p class=MsoNormal align=right style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:right;line-height:normal'><b><span style='font-size:25.0pt'>Technical
Design Document</span></b></p>

<p class=MsoNormal align=right style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:right;line-height:normal'><img width=613 height=7 id=image1.png
src="TDD%20template_files/image001.png" alt=><b><span style='font-size:
33.0pt'>[Incremental Game]</span></b></p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'><span style='font-size:33.0pt'>&nbsp;</span></p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'><span style='font-size:22.0pt'>&nbsp;</span></p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'>&nbsp;</p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'><span style='font-size:22.0pt'>&nbsp;</span></p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'><span style='font-size:22.0pt'>&nbsp;</span></p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'><span style='font-size:22.0pt'>&nbsp;</span></p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'><span style='font-size:22.0pt'>&nbsp;</span></p>

<p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
text-align:center;line-height:normal'><span style='font-size:22.0pt'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<span style='font-size:11.0pt;line-height:115%;font-family:"Calibri","sans-serif"'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal style='margin-bottom:10.0pt;line-height:115%'><span
style='font-size:16.0pt;line-height:115%;font-family:"Arial","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:21.6pt;text-indent:-21.6pt;line-height:normal'><b><span
style='font-size:16.0pt;font-family:"Arial","sans-serif"'>Content version
history</span></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<table class=a border=1 cellspacing=0 cellpadding=0 width=624 style='border-collapse:
 collapse;border:none'>
 <tr>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='color:black'>Time</span></b></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='color:black'>Ver</span></b></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='color:black'>Author</span></b></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='color:black'>Changes</span><span style='color:white'>/improvement</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='font-size:10.0pt'>01-01-2022</span></b></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>0.0</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Deri kurniawan</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Documen awal</span></p>
  </td>
 </tr>
 <tr>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='font-size:10.0pt'>25-01-2022</span></b></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>0.1</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Deri Kurniawan</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Penambahan firtur : </span></p>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>-entitas baru dengan mengumpulkan skor
  sebanyak banyaknya.</span></p>
  </td>
 </tr>
 <tr>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='font-size:10.0pt'>10-02-2022</span></b></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>0.2</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Deri kurniawan</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Menambahkan system penyimpanan local</span></p>
  </td>
 </tr>
 <tr>
  <td width=156 valign=top style='width:117.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b><span style='font-size:10.0pt'>20-02-2022</span></b></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>0.3</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Deri kurniawan</span></p>
  </td>
  <td width=156 valign=top style='width:117.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Menambahkan system penyimpanan could
  menggunakan firebase</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<span style='font-size:11.0pt;line-height:115%;font-family:"Calibri","sans-serif"'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal style='margin-bottom:10.0pt;line-height:115%'><span
style='font-size:16.0pt;line-height:115%;font-family:"Arial","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:21.6pt;text-indent:-21.6pt;line-height:normal'><b><span
style='font-size:16.0pt;font-family:"Arial","sans-serif"'>Table of Content</span></b></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>Template Version history</span></a><a
href="about:blank"><span style='color:#0563C1'>1</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="../../../data/TDD%20template.docx" target="_self"><span style='color:
blue'>Content version history</span></a><a href="about:blank"><span
style='color:#0563C1'>2</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>Table of Content</span></a><a
href="about:blank"><span style='color:#0563C1'>3</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="../../../data/TDD%20template.docx" target="_self"><span style='color:
blue'>1Introduction</span></a><a href="about:blank"><span style='color:#0563C1'>4</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>2Technical Overview</span></a><a
href="about:blank"><span style='color:#0563C1'>4</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>2.1Target System Requirements</span></a><a href="about:blank"><span
style='color:#0563C1'>4</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>2.2Tools Used</span></a><a href="about:blank"><span
style='color:#0563C1'>4</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>2.3Engines &amp; Middleware</span></a><a href="about:blank"><span
style='color:#0563C1'>5</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>2.4File Format</span></a><a href="about:blank"><span
style='color:#0563C1'>5</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>2.5Technical Code</span></a><a href="about:blank"><span
style='color:#0563C1'>5</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>3Technical Feature</span></a><a
href="about:blank"><span style='color:#0563C1'>5</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>3.1Feature A</span></a><a href="about:blank"><span
style='color:#0563C1'>5</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>3.2Feature B</span></a><a href="about:blank"><span
style='color:#0563C1'>6</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>4Technical Design</span></a><a
href="about:blank"><span style='color:#0563C1'>6</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>4.1System Architecture</span></a><a href="about:blank"><span
style='color:#0563C1'>6</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>4.2Class Diagram</span></a><a href="about:blank"><span
style='color:#0563C1'>7</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>4.3Database Diagram</span></a><a href="about:blank"><span
style='color:#0563C1'>8</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>5Administrative Data</span></a><a
href="about:blank"><span style='color:#0563C1'>8</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>5.1Server</span></a><a href="about:blank"><span
style='color:#0563C1'>8</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>5.2Database</span></a><a href="about:blank"><span
style='color:#0563C1'>8</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>5.3Other</span></a><a href="about:blank"><span
style='color:#0563C1'>8</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>6Reusable Codes</span></a><a
href="about:blank"><span style='color:#0563C1'>8</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>6.1FB Module</span></a><a href="about:blank"><span
style='color:#0563C1'>8</span></a></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:5.0pt;
margin-left:11.0pt;line-height:normal'><a href="about:blank"><span
style='color:blue'>6.2Blablabla Module</span></a><a href="about:blank"><span
style='color:#0563C1'>9</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><a
href="about:blank"><span style='color:blue'>7Other Notes</span></a><a
href="about:blank"><span style='color:#0563C1'>9</span></a></p>

<p class=MsoNormal style='margin-bottom:5.0pt;text-indent:14.2pt;line-height:
normal'><span style='color:#0563C1'><a href="../../../data/TDD%20template.docx">7.1
Feature Lainnya</a></span></p>

<p class=MsoNormal style='margin-bottom:5.0pt;line-height:normal'><span
style='color:#0563C1'> </span><a href="../../../data/TDD%20template.docx">7.2
Pembuatan diagram</a></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&#65532;</p>

<span style='font-size:11.0pt;line-height:115%;font-family:"Calibri","sans-serif"'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal style='margin-bottom:10.0pt;line-height:115%'><span
style='font-size:16.0pt;line-height:115%;font-family:"Arial","sans-serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:36.0pt;text-indent:-18.0pt;line-height:normal;border:none'><b><span
style='font-size:16.0pt;color:black'>1<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:16.0pt;font-family:"Arial","sans-serif";
color:black'>Introduction</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;line-height:normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:18.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>incremental game
merupakan game casual incremental yang dimana mengumpulkan koin sebanyak banyak
nya untuk membuka event tertentu agar dapat meningkatkan keceptan penambahan
jumlah koin pemain. Game ini menggunakan system save history secara local mau
pun could menggunakan system firebase sederhana, dimana score pemain akan
tersimpan ketika pemain menghubungkan perangkat ke jaringan seluler.</span></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:35.45pt;text-indent:-18.0pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>1.1<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>Purpose &amp; Objective</span></i></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;text-align:
justify;line-height:normal'><i>&nbsp;</i></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:17.45pt;margin-bottom:.0001pt;text-align:justify;line-height:normal'>Incremental
game ditargetkan untuk para pemain casual, terutama bagi pemain yang menyukai jenis
game incremental yang bisa dimain kan disela sela aktivitas luang pemain.</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:17.45pt;margin-bottom:.0001pt;text-align:justify;line-height:normal'>Target
utama dari permainan ini adalah mengumpulkan koin sebanyak banyak nya agar bisa
mendapatkan jumlah koin terbesar, dan dapat membuka, dan mengupgrade event agar
dapat menambahkan kecepatan dan besar koin yang dikumpulkan.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;text-align:
justify;line-height:normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:35.45pt;margin-bottom:.0001pt;text-align:justify;text-indent:-18.0pt;
line-height:normal;border:none'><b><i><span style='font-size:14.0pt;color:black'>1.2<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>Project Scope</span></i></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;text-align:
justify;line-height:normal'><i>&nbsp;</i></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:17.45pt;margin-bottom:.0001pt;line-height:normal'>Pada game ini
akan diimpelementasikan fitur-fitur berikut :</p>

<p class=MsoListParagraphCxSpFirst style='margin-top:0cm;margin-right:0cm;
margin-bottom:0cm;margin-left:56.25pt;margin-bottom:.0001pt;text-indent:-18.0pt;
line-height:normal'><span style='font-family:Symbol'><span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Dapat mengumpulkan koin secara otomatis setiap detik berdasarkan
jumlah koin persecond yang dimiliki pemain.</p>

<p class=MsoListParagraphCxSpMiddle style='margin-top:0cm;margin-right:0cm;
margin-bottom:0cm;margin-left:56.25pt;margin-bottom:.0001pt;text-indent:-18.0pt;
line-height:normal'><span style='font-family:Symbol'><span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Membuka dan mengupgrade even tertentu</p>

<p class=MsoListParagraphCxSpMiddle style='margin-top:0cm;margin-right:0cm;
margin-bottom:0cm;margin-left:56.25pt;margin-bottom:.0001pt;text-indent:-18.0pt;
line-height:normal'><span style='font-family:Symbol'><span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Menambahan koin ketika koin di click oleh pemain.</p>

<p class=MsoListParagraphCxSpMiddle style='margin-top:0cm;margin-right:0cm;
margin-bottom:0cm;margin-left:56.25pt;margin-bottom:.0001pt;text-indent:-18.0pt;
line-height:normal'><span style='font-family:Symbol'><span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Meningkatkan jumlah koin yang didapatkan ketika koin di click
pemain.</p>

<p class=MsoListParagraphCxSpLast style='margin-top:0cm;margin-right:0cm;
margin-bottom:0cm;margin-left:56.25pt;margin-bottom:.0001pt;text-indent:-18.0pt;
line-height:normal'><span style='font-family:Symbol'><span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Menyimpan history pemain secara local maupun could. </p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:36.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:
150%;border:none'><b><span style='font-size:16.0pt;line-height:150%;color:black'>2<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span></b><b><span
style='font-size:16.0pt;line-height:150%;font-family:"Arial","sans-serif";
color:black'>Technical Overview</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:3.0pt;
margin-left:35.45pt;text-indent:-18.0pt;line-height:150%;border:none'><b><i><span
style='font-size:14.0pt;line-height:150%;color:black'>2.1<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;line-height:150%;
font-family:"Arial","sans-serif";color:black'>Target System Requirements</span></i></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
150%'><b>Platform/OS</b>: android 4.1 API Level 16</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
150%'><b>RAM</b>: 1GB</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:35.45pt;text-indent:-18.0pt;line-height:150%;border:none'><b><i><span
style='font-size:14.0pt;line-height:150%;color:black'>2.2<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;line-height:150%;
font-family:"Arial","sans-serif";color:black'>Tools Used</span></i></b></p>

<table class=a0 border=1 cellspacing=0 cellpadding=0 width=624
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
  text-align:center;line-height:normal'><b><span style='color:black'>Users</span></b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
  text-align:center;line-height:normal'><b><span style='color:black'>Tool</span></b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal align=center style='margin-bottom:0cm;margin-bottom:.0001pt;
  text-align:center;line-height:normal'><b><span style='color:black'>Use</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Prog</b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>Firebase sdk</p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Dotnet 4</b></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Prog</b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>Unity</p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Ver 2018.3.3f1</b></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:35.45pt;text-indent:-18.0pt;line-height:150%;border:none'><b><i><span
style='font-size:14.0pt;line-height:150%;color:black'>2.3<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;line-height:150%;
font-family:"Arial","sans-serif";color:black'>Engines &amp; Middleware</span></i></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:17.45pt;margin-bottom:.0001pt;line-height:normal'>Game ini akan
dibuat menggunakan unity2D game angine. Dan system tampilan UI dalam
genggunakan system UI dari unity ditambah asset gambar yang telah dibuat agar
memudahkan pengerjaan dalam membuat game tersebut.</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:35.45pt;text-indent:-18.0pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>2.4<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>File Format</span></i></b></p>

<table class=a1 border=1 cellspacing=0 cellpadding=0 width=624
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>File </b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Extension</b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Description</b></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Asset</b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>.png,.jpg,.jpeg</p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>Image yang digunakan didalam permainan, baik image untuk UI maupun
  inGame.</p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Code Script</b></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>.cs</p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>Script game untuk game incremental</p>
  </td>
 </tr>
</table>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:35.45pt;margin-bottom:.0001pt;text-indent:-21.25pt;line-height:
normal;border:none'><b><i><span style='font-size:14.0pt;color:black'>2.5<span
style='font:7.0pt "Times New Roman"'>&nbsp; </span></span></i></b><b><i><span
style='font-size:14.0pt;font-family:"Arial","sans-serif";color:black'>Technical
Code</span></i></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:21.3pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:normal;
border:none'><b><span style='font-size:12.0pt;color:black'>2.5.1<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>Technical specification</span></b></p>

<table class=a2 border=1 cellspacing=0 cellpadding=0 width=624
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=312 valign=top style='width:234.0pt;border:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Type</b></p>
  </td>
  <td width=312 valign=top style='width:234.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Description</b></p>
  </td>
 </tr>
 <tr>
  <td width=312 valign=top style='width:234.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Platform</b></p>
  </td>
  <td width=312 valign=top style='width:234.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>Android Mobile</p>
  </td>
 </tr>
 <tr>
  <td width=312 valign=top style='width:234.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><b>Programing language</b></p>
  </td>
  <td width=312 valign=top style='width:234.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'>C#(C Sharp)</p>
  </td>
 </tr>
</table>

<p class=MsoNormal>&nbsp;</p>

<span style='font-size:11.0pt;font-family:"Calibri","sans-serif"'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:36.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:
normal;border:none'><b><span style='font-size:16.0pt;color:black'>3<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span></b><b><span
style='font-size:16.0pt;font-family:"Arial","sans-serif";color:black'>Technical
Feature</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:3.0pt;
margin-left:2.0cm;text-indent:-29.45pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>3.1<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;color:black'>Button
click pada coin</span></i></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:27.0pt;margin-bottom:.0001pt;text-indent:9.0pt;line-height:normal'>Pada
game, setiap kali sekitar koin ditekan maka akan ada pop up jumlah koin yang
didapatkan koin pemain akan ditambahkan berdasarkan jumlah koin yang didapat. </p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.1.1<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>Implementation 1 Button UI Unity</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'>Setiap daerah
sekitar coin di tekan maka akan ada pop up jumlah coint yang didapatkan oleh
pemain berdasarkan besar koin yang didapatkan oleh pemain.</p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.1.2<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;color:black'>Implementation
2 Script untuk tombol UI</span></b></p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal;border:none'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif";color:black'>Membuat
script yang dapat menambahkan jumlah koin pemain berdasarkan besar poin yang
bisa didapatkan pemain setiap kali daereah disekitar coin di tekan</span></p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.1.3<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>Selected Implementation</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:1.0cm;margin-bottom:.0001pt;line-height:normal'><span
style='font-family:"Times New Roman","serif"'>Fitur button UI dari unity yang
diletakan disekitar koin dan dibuat transparan agar pemain dapat melihat coin dan
dapat menekan daerah sekitar koin untuk menambahkan jumlah coin pemain</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'><i>&nbsp;</i></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:3.0pt;
margin-left:2.0cm;text-indent:-1.0cm;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>3.2<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;color:black'>Button
upgrade/ unlock event</span></i></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:19.35pt;margin-bottom:.0001pt;text-indent:9.0pt;line-height:normal'>Pada
game, pemain dapat mengupgrade event yang ada, dan dapat membuka event baru
pada game ketika coin yang dibutuhkan mencukupi.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.2.1<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;color:black'>Implementation
1-Creat prefab UI Button</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'>Button
upgrade/unlock event di buat menjadi prefabs agar ketika ingin menambahkan
event tidak perlu membuat button baru.</p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.2.2<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;color:black'>Implementation
2 Script untuk membuka even tertentu</span></b></p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal;border:none'><b><span
style='font-size:12.0pt;color:black'></span></b><span style='font-size:12.0pt;
color:black'>Membuat sript agar setiap kali coin mencapai jumlah tertentu maka
button upgrade atau unlock event akan terbuka dan ketika pemain mengupgrade
atau membuka event tertentu jumlah koin akan berkurang serta jumlah coint
persecond pemain akan bertambah dan even upgrade akan terkunci jika jumlah koin
tidak mencukupi. Serta membunculkan event baru ketika event lama terbuka. </span></p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.2.3<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>Selected Implementation</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>Mengubah button
upgrade/unlock event menjadi sebuah prefabs bertujuan agar game objek yang
fungsinya sama tidak terlalu menghabiskan ruang pada workspace, karena
menduplikat fungsi yang sama. Dan juga untuk membuat event yang banyak tidak
repot mengganti setiap button jika ada kesalahan, cukup mengganti text pada
game manager.</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:3.0pt;
margin-left:2.0cm;text-indent:-1.0cm;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>3.3<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;color:black'>Save and
load history local dan could dengan firebase</span></i></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:19.35pt;margin-bottom:.0001pt;text-indent:9.0pt;line-height:normal'>Pada
game, data pemain akan tersimpan secara could maupun local dalam waktu yang
ditentukan.dan pemain dapat melanjutkan permainan dengan cara meload nya.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.3.1<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;color:black'>Implementation
1- save and load histori local</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'>Pemain dapat
menyimpan data permainan terakhirnya kedalam memori dengan file kusus untuk
menyimpan data permainan, serta dapat melanjutkan permainan terakhir jika data
permainan ditemukan pada memori pemain.</p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.3.2<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;color:black'>Implementation
2 save and loat firebase</span></b></p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal;border:none'><span
style='font-size:12.0pt;color:black'>Setiap kali dalam waktu tertentu jika
pemain terhubung ke jaringan seluler maka pemain data pemain akan tersimpan
secara otomatis kedalam file could google.</span></p>

<p class=MsoNormal style='margin-top:10.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:9.0pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:
normal;border:none'><b><span style='font-size:12.0pt;color:black'>3.3.3<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>Selected Implementation</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>Menggunakan
firebase agar data pemain dapat disimpan melalui could dan tersimpan ke could
google. Agar lebih aman ,terjamin, dan terhintar dari data corrupt.</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>&nbsp;</span></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'></span></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:36.0pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:
normal;border:none'><b><span style='font-size:16.0pt;color:black'>4<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span></b><b><span
style='font-size:16.0pt;font-family:"Arial","sans-serif";color:black'>Technical
Design</span></b></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:21.3pt;text-indent:-18.0pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>4.1<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>Class Diagram</span></i></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'><img border=0 width=624 height=394 id="Picture 1"
src="https://github.com/deku31/tdd/blob/main/TDD template_files/image002.jpg"></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:21.3pt;text-indent:-18.0pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>4.2<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>Activity Diagram</span></i></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:1.0cm;margin-bottom:.0001pt;line-height:normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:1.0cm;margin-bottom:.0001pt;line-height:normal'><img border=0
width=624 height=229 id="Picture 3" src="https://github.com/deku31/tdd/blob/main/TDD%20template_files/activity%20diagram.jpg"></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:21.3pt;margin-bottom:.0001pt;text-indent:-21.25pt;line-height:
normal;border:none'><b><span style='font-size:16.0pt;color:black'>5<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:16.0pt;font-family:"Arial","sans-serif";
color:black'>Administrative Data</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:3.0pt;
margin-left:1.0cm;text-indent:-18.0pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>5.1<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>Server</span></i></b></p>

<table class=a3 border=1 cellspacing=0 cellpadding=0 width=624
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Item</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Value</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Note</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Host IP</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>142.250.185.110</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Domain name</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>console.firebase.google.com</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Username</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>derikurniawan8020190351@gmail.com</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Password</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>123456</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:1.0cm;text-indent:-18.0pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>5.2<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>Database</span></i></b></p>

<table class=a4 border=1 cellspacing=0 cellpadding=0 width=624
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Item</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Value</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Note</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Host IP</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Domain name</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Server username</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Server password</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>DB username</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>DB password</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:1.0cm;text-indent:-18.0pt;line-height:normal;border:none'><b><i><span
style='font-size:14.0pt;color:black'>5.3<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;font-family:"Arial","sans-serif";
color:black'>Other</span></i></b></p>

<table class=a5 border=1 cellspacing=0 cellpadding=0 width=624
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Item</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Value</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Note</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Google store account</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><u><span style='font-size:10.0pt;color:blue'><span style='text-decoration:
   none'>&nbsp;</span></span></u></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Apple developer id</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><u><span style='font-size:10.0pt;color:blue'><span style='text-decoration:
   none'>&nbsp;</span></span></u></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Username</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=208 valign=top style='width:156.0pt;border:solid black 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>Password</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=208 valign=top style='width:156.0pt;border-top:none;border-left:
  none;border-bottom:solid black 1.0pt;border-right:solid black 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
  normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:36.0pt;text-indent:-18.0pt;line-height:normal;border:none'><b><span
style='font-size:16.0pt;color:black'>6<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:16.0pt;font-family:"Arial","sans-serif";
color:black'>Reusable Codes</span></b></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
0cm;margin-left:35.45pt;margin-bottom:.0001pt;text-indent:-18.0pt;line-height:
normal;border:none'><b><i><span style='font-size:14.0pt;color:black'>6.1<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></i></b><b><i><span style='font-size:14.0pt;color:black'>Firebase</span></i></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:42.55pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:normal;
border:none'><b><span style='font-size:12.0pt;color:black'>6.1.1<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>Description</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:33.55pt;margin-bottom:.0001pt;line-height:normal'>Modul ini
digunakan untuk could save dan analitycs pada unity yang menggunakan firebase.
Seperti pada saat kita akan menyimpan jumlah koin atau menyimpan level dan
jumlah even yang telah terbuka kita dapat menggunakan modul ini untuk
menyimpan data kedalam server. Serta kitajuga dapat menganalisis aktivitas kita
saat bermain permainan yang telah terhubung dengan firebase.</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:33.55pt;margin-bottom:.0001pt;line-height:normal'> </p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:33.55pt;margin-bottom:.0001pt;line-height:normal'>Modul ini terdiri
dari class bernama AnalyticsManager.cs, dan UserDataManager.cs</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'>&nbsp;</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:42.55pt;margin-bottom:.0001pt;text-indent:-9.0pt;line-height:normal;
border:none'><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>6.1.2<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:12.0pt;font-family:"Cambria","serif";
color:black'>How to Use</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:33.55pt;margin-bottom:.0001pt;line-height:normal;border:none'><b><span
style='font-size:12.0pt;font-family:"Cambria","serif";color:black'>&nbsp;</span></b></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:42.55pt;margin-bottom:.0001pt;line-height:normal;border:none'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif";color:black'>Ketika
ada sebuah class fitur yang perlu disimpan aktivitasny, maka panggil class </span>UserDataManager
pada script yang berhubungan, untuk menyimpan aktivitas fitur tersebut.</p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:42.55pt;margin-bottom:.0001pt;line-height:normal;border:none'>Dan
pada class UserDataManager akan dipanggil class AnalyticsManager untuk
menganalisis perubahan yang apa saja yang dilakukan.</p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:36.0pt;text-indent:-18.0pt;line-height:normal;border:none'><b><span
style='font-size:16.0pt;color:black'>7<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:16.0pt;font-family:"Arial","sans-serif";
color:black'>Other Notes</span></b></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:72.0pt;text-indent:-18.0pt;line-height:normal;border:none'><b><span
style='font-size:14.0pt;color:black'>7.1<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:14.0pt;color:black'>Feature lainnya
</span></b></p>

<p class=MsoListParagraphCxSpFirst style='margin-top:12.0pt;margin-right:0cm;
margin-bottom:3.0pt;margin-left:108.0pt;text-indent:-18.0pt;line-height:normal;
border:none'><span style='font-size:12.0pt;font-family:Symbol;color:black'><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:12.0pt;font-family:"Times New Roman","serif";
color:black'>Popup achipment ketika unlock event baru</span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-top:12.0pt;margin-right:0cm;
margin-bottom:3.0pt;margin-left:108.0pt;text-indent:-18.0pt;line-height:normal;
border:none'><span style='font-size:12.0pt;font-family:Symbol;color:black'><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:12.0pt;font-family:"Times New Roman","serif";
color:black'>Pupup koin saat ditap diarea sekitar koin</span></p>

<p class=MsoListParagraphCxSpLast style='margin-top:12.0pt;margin-right:0cm;
margin-bottom:3.0pt;margin-left:108.0pt;text-indent:-18.0pt;line-height:normal;
border:none'><span style='font-size:12.0pt;font-family:Symbol;color:black'><span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:12.0pt;font-family:"Times New Roman","serif";
color:black'>Menu load game diawal game</span></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:72.0pt;text-indent:-18.0pt;line-height:normal;border:none'><b><span
style='font-size:14.0pt;color:black'>7.2<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></b><b><span style='font-size:14.0pt;color:black'>Pembuatan
diagram</span></b></p>

<p class=MsoNormal style='margin-top:12.0pt;margin-right:0cm;margin-bottom:
3.0pt;margin-left:72.0pt;line-height:normal;border:none'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif";color:black'>Dalam
pembuatal diagram menggunakan Bahasa khusus yaitu UML(Unified Modelling
Laguage), melalui situs draw.io</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal'><i>&nbsp;</i></p>

<p class=MsoNormal style='margin-top:0cm;margin-right:0cm;margin-bottom:0cm;
margin-left:36.0pt;margin-bottom:.0001pt;line-height:normal'><span
style='font-size:12.0pt;font-family:"Times New Roman","serif"'>&nbsp;</span></p>

<span style='font-size:11.0pt;line-height:107%;font-family:"Calibri","sans-serif"'><br
clear=all style='page-break-before:always'>
</span>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

</div>

</body>

</html>
