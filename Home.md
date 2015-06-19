Welcome to the digital_life_weenote wiki!
presentation given to URGO students May 2015

to make new slide, put info between <div></div>
name with .html
Open browser File->open

arrow to go to next slide
<!DOCTYPE html><html><head><title>Managing Your Digital Life</title><meta charset="utf-8" /><meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0" /><style type='text/css'>
body {
  font-family: 'Helvetica';
  letter-spacing:-5px;
  background:#000;
  background-size:100%;
  color:#fff;
  margin:0;
  padding:0;
  font-weight:bold;
}

h1, h2, h3, p {
  margin:0;
}

em, a {
  font-style:normal;
  color:#8dbd0c;
}

a {
  background: #34d0e7;
  color:#000;
  text-decoration:none;
}

img {
  width:100%;
}

div {
  cursor:pointer;
  cursor:hand;
  position:absolute;
  top:0px;
  left:0px;
  padding:75px;
  line-height:97%;
}

div.center {
  text-align:center;
}

div.imageText {
  text-shadow:0px 0px 5px rgba(0,0,0,0.2);
}
</style><script type='text/javascript'>
window.onload = function() {
    var s = document.getElementsByTagName('div'), cur = 0, ti;
    if (!s) return;
    function go(n) {
        cur = n;
        var i = 1e3, e = s[n], t;
        for (var k = 0; k < s.length; k++) s[k].style.display = 'none';
        e.style.display = 'inline';
        e.style.fontSize = i + 'px';
        if (e.firstChild.nodeName === 'IMG') {
            document.body.style.backgroundImage = 'url(' + e.firstChild.src + ')';
            e.firstChild.style.display = 'none';
            if ('classList' in e) e.classList.add('imageText');
        } else {
            document.body.style.backgroundImage = '';
            document.body.style.backgroundColor = e.style.backgroundColor;
        }
        if (ti !== undefined) window.clearInterval(ti);
        t = parseInt(e.getAttribute('time-to-next') || 0, 10);
        if (t > 0) ti = window.setTimeout(fwd, (t * 1000));
        while (
            e.offsetWidth > window.innerWidth ||
            e.offsetHeight > window.innerHeight) {
            e.style.fontSize = (i -= 2) + 'px';
            if (i < 0) break;
        }
        e.style.marginTop = ((window.innerHeight - e.offsetHeight) / 2) + 'px';
        if (window.location.hash !== n) window.location.hash = n;
        document.title = e.textContent || e.innerText;
    }
    document.onclick = function() { go(++cur % (s.length)); };
    function fwd() { go(Math.min(s.length - 1, ++cur)); }
    function rev() { go(Math.max(0, --cur)); }
    document.onkeydown = function(e) {
        if (e.which === 39) fwd();
        if (e.which === 37) rev();
    };
    document.ontouchstart = function(e) {
        var x0 = e.changedTouches[0].pageX;
        document.ontouchend = function(e) {
            var x1 = e.changedTouches[0].pageX;
            if (x1 - x0 < 0) fwd();
            if (x1 - x0 > 0) rev();
        };
    };
    function parse_hash() {
        return Math.max(Math.min(
            s.length - 1,
            parseInt(window.location.hash.substring(1), 10)), 0);
    }
    if (window.location.hash) cur = parse_hash() || cur;
    window.onhashchange = function() {
        var c = parse_hash();
        if (c !== cur) go(c);
    };

    go(cur);
};
</script></head><body>
<div>Manage your digital <em>Stuff</em> <br>press-> to continue</div>
    <div><br><em>Research is messy</em><br></div>
    <div>Managing your digital stuff is <em>key</em></div>
	<div>Stuff like</div>
	<div><img src="http://www.iconarchive.com/show/soft-scraps-icons-by-hopstarter/Adobe-PDF-Document-icon.html" alt="pdf logo" /> pdf files</div>
	<div><img src="http://www.iconarchive.com/show/microsoft-office-2013-icons-by-carlosjj/Word-icon.html" alt="word icon" />word files</div>
	<div>data sets</div>
	<div>images</div>
	<div>journal articles <br><em>CITATIONS</em></br>bibliography</div>
	<div>(session on bibliograpy management coming later....)</div>
    <div>Step ①</div>
    <div> <br>IDENTIFY<em> </em> </br> </div>
	<div>"Document 1" <em> NO</em><br>"File 2 revision"</br> <em>NO</em></div>
	<div>URGO_Application.doc <br>URGO_ProjectOutline.doc</br>
	</div>
	<div>Unique <br>Meaningful</br><br>Scannable</br></div>
	<div>File naming is <em>NOT</em>optional!</div>
    <div>Step ②</div>
    <div><br><em> ORGANIZE </em></br></div>
	<div>Use a citation manager</div>
	<div>RefWorks <br>Zotero</br><br>ChemWorx</br></br>Mendeley</br></div>
    <div>Step ③</div>
    <div><br><em>Sync </em>Share</br></div>
	<div>Google Drive <br>Dropbox</br><br>Evernote</br> </div>
	<div>Multiple computers ->SAME FILES</div>
    <div>Step ④</div>
    <div>SAVE<br><em> BACKUP</em></br></div>
	<div>USB drive<br>cloud storage</br>Jungle Disk</div>
    <div>STEP ⑤</div>
    <div>Save in simple<br><em> OPEN</em></br>formats</div>
	<div>URGOletter.docx->URGOletter.txt<br></div>
	<div>	URGOExperimentDay1.pdf->URGOExperimentDay1.rtf</div>
	<div>URGODay1TestResults.xlsx->URDODay1TestResults.csv</div>
	<div>STEP ⑥</div>
	<div>Migrate<br> <em>End of Project </em> </br></div>
	<div>More help<br> Library of Congress </br>http://www.digitalpreservation.gov/personalarchiving/</div>
	<div>National Science Foundation <br>https://www.nsf.gov/news/news_summ.jsp?</br></div>
		<div>Google & Library Catalog search terms</div>
		<div>Digital Asset Management</div>
<div>Digital Preservation</div>

<div>Institutional Repository</div>
<div>Metadata management</div>
<div>Computer files--Management</div>
<div>See a librarian!</div>
<div>Thank you</div>
<div>presentation software <em>Big</em> http://www.macwright.org/big/ and <br><em>weenote</em> https://github.com/jed/weenote</div>

</html>
<!--⑦ ⑧ ⑨ ⑩ ⓫ ⓬ ⓭-->
