# Dnes na louku, zítra na Mars

Stránka s hrami, rodinnými výlety a videi z projektů INNOMETHOD a Mobilní učebna KONEKT-ED pro weby členských obcí Sdružení měst a obcí Východní Moravy.

Adresa: https://sdruzeni-mest-a-obci-vychodni-moravy.github.io/hry-a-vylety/

## Vložení na web obce

```html
<iframe id="smovm-hry" src="https://sdruzeni-mest-a-obci-vychodni-moravy.github.io/hry-a-vylety/" title="Hry, výlety a filmy" style="width:100%;height:7000px;border:0" allow="autoplay; fullscreen"></iframe>
<script>
addEventListener('message',function(e){var f=document.getElementById('smovm-hry'),d=e.data||{};if(e.source!==f.contentWindow)return;
if(d.smovmVyska)f.style.height=d.smovmVyska+'px';
if(d.smovmPosun!=null)scrollTo({top:f.getBoundingClientRect().top+scrollY+d.smovmPosun,behavior:'smooth'})});
</script>
```

Projekty jsou spolufinancovány Evropskou unií z programu Interreg Slovensko – Česko 2021–2027.
