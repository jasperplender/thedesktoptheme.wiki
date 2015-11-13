<!DOCTYPE html>
<html>
<head>

<meta name="text:Audio url" content="http://www.soundjay.com/misc/sounds/bell-ringing-01.mp3" />
<meta name="text:Audio text" content="Title - Artist" />
<meta name="description" content="{MetaDescription}" />
<meta name="text:Google Analytics ID" content="UA-XXXXX-X" />

<meta name="color:Background color" content="#F77D7D" />
<meta name="image:Background image" content="https://d13yacurqjgara.cloudfront.net/users/108482/screenshots/1355879/attachments/193117/Space-Desktop.jpg" />

<meta name="if:Audio" content="1"/>
<meta name="if:Archive" content="1"/>
<meta name="if:Color Toggle" content="1"/>
<meta name="if:Fullscreen Toggle" content="1"/>
<meta name="if:Download Wallpaper" content="1"/>
<meta name="if:Drawing App" content="1"/>

<meta name="Avatar shape" content="circle" title="Circle">
<meta name="Avatar shape" content="square" title="Square">


        <meta name="if:Facebook" content="1"/>
        <meta name="if:Dribbble" content="0"/>
        <meta name="if:Tumblr" content="0"/>
        <meta name="if:Youtube" content="0"/>
        <meta name="if:Instagram" content="1"/>
        <meta name="if:Spotify" content="0"/>
        <meta name="if:Vimeo" content="0"/>
        <meta name="if:Googleplus" content="0"/>
        <meta name="if:Medium" content="0"/>
        <meta name="if:Pinterest" content="0"/>
        <meta name="if:Twitter" content="1"/>
        
        <meta name="text:Facebook link" content="http://www.facebook.com"/>
        <meta name="text:Dribbble link" content="http://www.dribbble.com"/>
        <meta name="text:Tumblr link" content="http://www.tumblr.com"/>
        <meta name="text:Youtube link" content="http://www.youtube.com"/>
        <meta name="text:Instagram link" content="http://www.instagram.com"/>
        <meta name="text:Spotify link" content="http://www.spotify.com"/>
        <meta name="text:Vimeo link" content="http://www.vimeo.com"/>
        <meta name="text:Googleplus link" content="http://www.plus.google.com"/>
        <meta name="text:Medium link" content="http://www.medium.com"/>
        <meta name="text:Pinterest link" content="http://www.pinterest.com"/>
        <meta name="text:Twitter link" content="http://www.twitter.com"/>

<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.4.0/css/font-awesome.min.css">
<link href='https://fonts.googleapis.com/css?family=Share+Tech+Mono' rel='stylesheet' type='text/css'>
<script src="http://static.tumblr.com/j9zrgpw/Pikmg130a/jquery-1.7.1.min.js"></script>
<script src="//code.jquery.com/ui/1.10.4/jquery-ui.js"></script>

<script>
(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
})(window,document,'script','//www.google-analytics.com/analytics.js','ga');
ga('create', '{text:Google Analytics ID}', 'tumblr.com');
ga('send', 'pageview');
</script>



<script>
    onResize = function() {
    if($(window).width() < 885) {
        $('').css('', '');
    } else {
        $('').attr('style', '');
    }
}

$(document).ready(onResize);
$(window).resize(onResize);
</script>





<script>
    function toggleFullScreen() {
  if ((document.fullScreenElement && document.fullScreenElement !== null) ||    
   (!document.mozFullScreen && !document.webkitIsFullScreen)) {
    if (document.documentElement.requestFullScreen) {  
      document.documentElement.requestFullScreen();  
    } else if (document.documentElement.mozRequestFullScreen) {  
      document.documentElement.mozRequestFullScreen();  
    } else if (document.documentElement.webkitRequestFullScreen) {  
      document.documentElement.webkitRequestFullScreen(Element.ALLOW_KEYBOARD_INPUT);  
    }  
  } else {  
    if (document.cancelFullScreen) {  
      document.cancelFullScreen();  
    } else if (document.mozCancelFullScreen) {  
      document.mozCancelFullScreen();  
    } else if (document.webkitCancelFullScreen) {  
      document.webkitCancelFullScreen();  
    }  
  }  
}
</script>


<script>
    $(document).ready(function() {
    var audioElement = document.createElement('audio');
    audioElement.setAttribute('src', '{text:Audio url}');
    
    audioElement.addEventListener('ended', function() {
        this.currentTime = 0;
        this.play();
    }, false);
    
    $('#play').click(function() {
        audioElement.play();
    });
    
    $('#pause').click(function() {
        audioElement.pause();
    });
});
</script>
<script>
function startTime() {
    var today=new Date();
    var h=today.getHours();
    var m=today.getMinutes();
    var s=today.getSeconds();
    m = checkTime(m);
    s = checkTime(s);
    document.getElementById('txt').innerHTML = h+":"+m+":"+s;
    var t = setTimeout(function(){startTime()},500);
}

function checkTime(i) {
    if (i<10) {i = "0" + i};  // add zero in front of numbers < 10
    return i;
}
</script>
<script>
    var counter = 1,
    int = setInterval(function(){
    $("#battery").attr("class", "fa fa-battery-" + counter);
    if (counter === 4){
        counter = 0;
    } else {
        counter++;
    }
}, 1000);
</script>
<script>
    $("i.fa.fa-music").click(function(){
    $("#window2").show();
})
</script>
<style>
body {
    margin: 0px;
    overflow: hidden;
    position: fixed;
    width: 100%;
    height: 100%;
    font-family: 'Share Tech Mono', helvetica;
    background-color: #000;
    transition: 2s;
    -webkit-font-smoothing: antialiased;
}
#menubar {
    background: #dedede;
    padding: 10px;
    font-weight: bold;
    border-bottom: 0px solid #000;
    -webkit-touch-callout: none;
    -webkit-user-select: none;
    -khtml-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none;
}
#menubar span:hover {
    background-color: black;
    color: #dedede;
}
#menubar span {
    padding: 10px 5px;
    cursor: pointer;
}
.spanwrap {
    right: 5px;
    top: 0px;
    padding: 0px;
    cursor: default !important;
}
span.spanwrap:hover {
    background: transparent !important;
    color: #000!important;
}
#desktop {
    width: 100%;
    height: 100%;
    position: absolute;
    background: {color:Background color} url("{image:Background image}")no-repeat center center fixed; 
    -webkit-background-size: cover;
    -moz-background-size: cover;
    -o-background-size: cover;
    background-size: cover;
}
#desktopitems {
    right: 0px;
    vertical-align: top;
    padding: 30px;
    position: absolute;
    z-index: 0;
    -webkit-touch-callout: none;
    -webkit-user-select: none;
    -khtml-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    text-align: right;
    user-select: none;
    width: 300px;
    max-height: 100%;
    user-select: none;
}
#desktopitem {
    margin-left: auto;
    text-align: center;
    border-radius: 10px;
    vertical-align: top;
    width: 100px;
    margin-bottom: 30px;
    cursor: pointer;
    text-shadow: 0px 1px 3px rgba(0, 0, 0, 0.75);
    word-break: break-all;
    display: inline-block;
}
#desktopitem i {
    font-size: 25px;
    margin-bottom: 6px;
}
#desktopitem p {
    margin: 0px;
    font-weight: bold;
}
#windows {
    height: 100%;
    width: 100%;
    position: absolute;
}
.window {
    max-width: 700px;
    background: white;
    border: 0px solid;
    border-radius: 5px 5px 0px 0px;
    margin: 30px 30px 70px 30px;
    position: absolute;
    box-shadow: 0px 12px 24px rgba(0,0,0,0.35);
}
.window .windowhandle {
    font-weight: bold;
    border-bottom: 0px solid;
    padding: 10px 30px;
    cursor: move;
    background: #dedede;
    border-radius: 4px 4px 0px 0px;
    -webkit-touch-callout: none;
    -webkit-user-select: none;
    -khtml-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none;
}
.window #content {
    padding: 30px;
    max-height: 500px;
    overflow-x: hidden;
}
iframe#tumblr_controls {
top: 0% !important;
right:0% !important; 
display:none !important;
}
a {
    color: inherit;
    text-decoration: none;
}
::selection {
  background: #000;
  color: #fff;
}
::-moz-selection {
  background: #000;
  color: #fff;
}
i.fa.fa-times {
    position: absolute;
    right: 30px;
    cursor: pointer;
}
#footertext {
    position: absolute;
    bottom: 50px;
    right: 30px;
    color: white;
    text-align: right;
    z-index: 1000;
    text-shadow: 1px 2px #000;
    transition: 1s;
}
#footertext img{
    max-height: 45px;
}
#footertext:hover {
    opacity: 1;
}
#desktopitem a, #desktopitem {
    color: white;
}
#search {
    border: 0px solid black;
    font-family: inherit;
    outline: none;
    font-size: inherit;
    width: 120px;
    margin-top: -3px;
    display: none;
}
form {
    display: inherit;
}
.post.photo img {
    width: 100%;
}
#posts {
    list-style: none;
    padding-left: 0px;
}
.gray {
    -webkit-filter: grayscale(100%);
    -moz-filter: grayscale(100%);
    -ms-filter: grayscale(100%);
    -o-filter: grayscale(100%);
    filter: grayscale(100%);
    filter: gray; /* IE 6-9 */
    filter: url("data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\'><filter id=\'grayscale\'><feColorMatrix type=\'matrix\' values=\'0.3333 0.3333 0.3333 0 0 0.3333 0.3333 0.3333 0 0 0.3333 0.3333 0.3333 0 0 0 0 0 1 0\'/></filter></svg>#grayscale"); 
}
.square {
}
.circle {
    border-radius: 100px;
}
#paint {
    height: 300px;
    width: 450px;
    border: 1px solid #dedede;
    cursor: crosshair;
    margin-bottom: 10px;
    -webkit-touch-callout: none;
    -webkit-user-select: none;
    -khtml-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none;
    -webkit-background-size: cover;
    -moz-background-size: cover;
    -o-background-size: cover;
    background-size: cover;
}
#paint span {
    margin-left: 30px;
    margin-top: 65px;
}
#paintbackground {
    position: absolute;
    bottom: 0px;
    left: 30px;
}
input[name='myFileSelect'] {
    color: blue;
}
#wallpaperbackground {
    position: absolute;
    height: 14px;
    width: 24px;
    border-radius: 2px;
    margin-top: 3px;
    margin-left: 1px;
}
li.post {
    margin-bottom: 50px;
}
{CustomCSS}
</style>
</head>

<body>

<div id="menubar">
    <span class="spanhome" class="spanwrap" style="background-color: #dedede !important;padding: 0px;position: absolute;margin-top: -3px;"><a href="/"><img src="{PortraitURL-24}" class="{AvatarShape}"></a></span>
    <a href="/"><span class="span" style="margin-left: 30px;">{title}</span></a>
    {block:IfFullscreenToggle}
    <span id="fullscreen" onclick="toggleFullScreen()">Fullscreen <i class="fa fa-toggle-off"></i></span>
    <script>
    $('#fullscreen').click(function() {
       $("#fullscreen i").toggleClass('fa-toggle-on fa fa-toggle-off fa');
    });
    </script>
    {/block:IfFullscreenToggle}
    {block:IfColorToggle}
    <span id="color">Color <i class="fa fa-toggle-on"></i></span>
    <script>
    $('#color').click(function() {
       $("body").toggleClass("gray");
       $("#color i").toggleClass('fa-toggle-on fa fa-toggle-off fa');
    });
    </script>
    {/block:IfColorToggle}

    <span class="spanwrap" style="position: absolute;">
{block:IfFacebook}<span><a href="{text:Facebook link}" target="_blank"><i class="fa fa-facebook"></i></span></a>{/block:IfFacebook}
    {block:IfDribbble}<span><a href="{text:Dribbble link}" target="_blank"><i class="fa fa-dribbble"></i></span></a>{/block:IfDribbble}
    {block:IfTumblr}<span><a href="{text:Tumblr link}" target="_blank"><i class="fa fa-tumblr"></i></span></a>{/block:IfTumblr}
    {block:IfYoutube}<span><a href="{text:Youtube link}" target="_blank"><i class="fa fa-youtube"></i></span></a>{/block:IfYoutube}
    {block:IfInstagram}<span><a href="{text:Instagram link}" target="_blank"><i class="fa fa-instagram"></i></span></a>{/block:IfInstagram}
    {block:IfSpotify}<span><a href="{text:Spotify link}" target="_blank"><i class="fa fa-spotify"></i></span></a>{/block:IfSpotify}
    {block:IfVimeo}<span><a href="{text:Vimeo link}" target="_blank"><i class="fa fa-vimeo"></i></span></a>{/block:IfVimeo}
    {block:IfGoogleplus}<span><a href="{text:Googleplus link}" target="_blank"><i class="fa fa-google-plus"></i></span></a>{/block:IfGoogleplus}
    {block:IfMedium}<span><a href="{text:Medium link}" target="_blank"><i class="fa fa-medium"></i></span></a>{/block:IfMedium}
    {block:IfPinterest}<span><a href="{text:Pinterest link}" target="_blank"><i class="fa fa-pinterest-p"></i></span></a>{/block:IfPinterest}
    {block:IfTwitter}<span><a href="{text:Twitter link}" target="_blank"><i class="fa fa-twitter"></i></span></a>{/block:IfTwitter}
    
        <span class="spanwrap" id="txt">
            <body onload="startTime()">
        </span>
        <span id="mute">
        <i class="fa fa-volume-up"></i>
        <script>
            $(document).ready(function(){
                $("#mute").click(function(){
                    $("#mute i").toggleClass('fa-volume-off fa fa-volume-up fa');
                });
            });
        </script>
        <script>
            var audio = document.getElementById('audio');
            document.getElementById('mute').addEventListener('click', function (e)
            {
                e = e || window.event;
                audio.muted = !audio.muted;
                e.preventDefault();
            }, false);
        </script></span>
        <span class="spanwrap" style="display: none;"><i id="battery" class="fa fa-battery-0"></i></span>
        <span class="spanwrap">
<form action="/search" method="get">
    <input id="search" type="text" name="q" value="{SearchQuery}" autofocus/>
</form>
 </span>
<span id="searchtoggle" class="span">
<form action="/search" method="get">
    <i type="submit" class="fa fa-search"></i> 
</form>
<script>
            $(document).ready(function(){
                $("#searchtoggle").click(function(){
                    $("#search").toggle();
                    $( "#search" ).focus();
                });
            });
        </script>
</span>
 
    </span>
    
</div>

<div id="desktop">
<div id="footertext">
    <a href="jasperplender.nl" style="cursor: help;">By Jasper</a>
</div>
    <div id="windows">

<div id="desktopitems">
    {block:IfAudio}
        <div id="desktopitem" class="musictoggle">
            <i class="fa fa-music"></i><br>My favorite song.mp3
<script>
$(document).ready(function(){
    $(".musictoggle").click(function(){
        $("#window2").show();
    });
});
</script> 
        </div>
        {/block:IfAudio}
        {block:Pages}
        <div id="desktopitem">
            <a href="{URL}"><i class="fa fa-file-text"></i></i><br>{Label}</a>
        </div> 
    {/block:Pages}
    {block:IfDownloadWallpaper}
     <div id="desktopitem">
            <a href="{image:Background image}" download>
            <img id="wallpaperbackground" src="{image:Background image}">
            <i class="fa fa-television"></i><br>Wallpaper</a>
        </div>
        {/block:IfDownloadWallpaper}
    {block:SubmissionsEnabled} 
        <div id="desktopitem">
            <a href="/submit"><i class="fa fa-cloud-upload"></i></i><br>{SubmitLabel}</a>
        </div>
    {/block:SubmissionsEnabled} 
    {block:AskEnabled}
        <div id="desktopitem">
            <a href="/ask"><i class="fa fa-question"></i></i><br>{AskLabel}</a>
        </div>
    {/block:AskEnabled}
    {block:IfArchive}
        <div id="desktopitem">
            <a href="/archive"><i class="fa fa-archive"></i></i><br>Archive</a>
        </div>
    {/block:IfArchive}
     {block:IfDrawingApp}
        <div id="desktopitem" class="drawingapptoggle">
            <a><i class="fa fa-paint-brush"></i></i><br>Drawing<br>Application</a>
<script>
$(document).ready(function(){
    $(".drawingapptoggle").click(function(){
        $("#window4").show();
    });
});
</script> 
        </div>
    {/block:IfDrawingApp}
    </div>
    
        <div id="window1" class="window" style="left: 0px; top: 0px; width: 300px;">
            <div class="windowhandle">
            <span>
            <i class="fa fa-info"></i>
            </span>Welcome<i class="fa fa-times"></i></div>
            <div id="content">
            {Description}
<script>
    (function() {
    var highest = 2000;

    $.fn.bringToTop = function() {
        this.css('z-index', ++highest); // increase highest by 1 and set the style
    };
})();

$('#window1').mousedown(function() {
    $("#window1").bringToTop();
});
</script>
            </div>
        </div>
        {block:IfAudio}
        <div id="window2" class="window" style="display: none;right: 50px; top: 20px; width: 300px; z-index: 10;">
            <div class="windowhandle">
            <span>
            <i class="fa fa-music"></i>
            </span>Audio player<i class="fa fa-times"></i></div>
            <div id="content">
                <i id="play" class="fa fa-play" style="cursor: pointer;"></i>
                <i id="pause" class="fa fa-pause" style="cursor: pointer; display: none;"></i>
                {text:Audio text}
<script>
$(document).ready(function(){
    $("#play").click(function(){
        $( this ).hide();
        $( "#pause" ).show();
    });
    $("#pause").click(function(){
        $( this ).hide();
        $( "#play" ).show();
    });
});
</script>          
<script>
    (function() {
    var highest = 2000;

    $.fn.bringToTop = function() {
        this.css('z-index', ++highest); // increase highest by 1 and set the style
    };
})();

$('.musictoggle, #window2').mousedown(function() {
    $("#window2").bringToTop();
});
</script>
            </div>
        </div>{/block:IfAudio}
        

<div id="window4" class="window" style="display: none;">
    <div class="windowhandle">
    <span>
    <i class="fa fa-paint-brush"></i></span> Drawing program<i class="fa fa-times"></i>
    </div>
    <div id="content" style="text-align: right; padding-bottom: 10px;">

    <div id="paint">

        <script>
$(document).ready(function() {
  var draw = false;

  $("#paint").mousedown(function(){ draw = true; }); // draw on mousedown
  $("#paint").mouseup(function(){ draw = false; }); // do not draw on mouseup

  $("#paint").mousemove(function(e) {
    if(draw == true) { // if mousedown
      // make a pixel (5X5) at mouse position
      pointer = $('<span>').css({
        'position':'absolute',
        'background-color':'#000',
        'width':'4px',
        'height':'4px',
        containment: "#paint",
        top: e.offsetY ,    //offsets
        left: e.offsetX   //offsets
      });

      //append it to body
      $("#paint").append(pointer);
    }
  });
});
</script>
    </div>
<span style="cursor: pointer;">
<span id="trash" style="cursor: pointer;"><i class="fa fa-trash" style="font-size: 20px;"></i> Clear</span>

<script>
$(document).ready(function(){
    $("#trash").click(function(){
        $( "#paint" ).empty();
        $( "#paint" ).css("background", "none");
    });
});
</script>     

<script>
    (function() {
    var highest = 2000;

    $.fn.bringToTop = function() {
        this.css('z-index', ++highest); // increase highest by 1 and set the style
    };
})();

$('.drawingapptoggle, #window4').mousedown(function() {
    $("#window4").bringToTop();
});
</script>
    </div>
</div>




        <div id="window3" style="left: 280px; top: 70px; width: 700px;" class="window">
            <div class="windowhandle">
            <span>
            <script>
                function goBack() {
                    window.history.back();
                }
            </script>
            <script>
            function goForward() {
                window.history.forward();
            }
            </script>
            <i style="cursor: pointer;" onclick="goBack()"class="fa fa-chevron-left"></i> <i style="cursor: pointer;" onclick="goForward()"class="fa fa-chevron-right"></i> <i class="fa fa-globe"></i>
            </span><span id="currenturl"></span>

<script>
    var x = location.href;
    document.getElementById("currenturl").innerHTML = x;
</script>

            <i class="fa fa-times"></i></div>
            <div id="content">
            {block:SearchPage}
            {lang:Your search for SearchQuery returned SearchResultCount results}
            {/block:SearchPage}
                <ol id="posts">
            {block:Posts}{block:Text}
                    <li class="post text">
                    {block:IndexPage} 
                    <i class="fa fa-align-left"></i> - {TimeAgo}
                    {/block:IndexPage} 
                        {block:Title}
                            <h3><a href="{Permalink}">{Title}</a></h3>
                        {/block:Title}{Body}
                    </li>
                {/block:Text}{block:Photo}
                    <li class="post photo">
                    <i class="fa fa-picture-o"></i> - {TimeAgo}
                        <img src="{PhotoURL-500}" alt="{PhotoAlt}"/>

                        {block:Caption}
                            <div class="caption">{Caption}</div>
                        {/block:Caption}
                    </li>
                {/block:Photo}{block:Panorama}
                    <li class="post panorama">
                        {LinkOpenTag}
                            <img src="{PhotoURL-Panorama}" alt="{PhotoAlt}"/>
                        {LinkCloseTag}{block:Caption}
                            <div class="caption">{Caption}</div>
                        {/block:Caption}
                    </li>
                {/block:Panorama}{block:Photoset}
                    <li class="post photoset">
                   <i class="fa fa-picture-o"></i> ({PhotoCount}) - {TimeAgo}
                        {Photoset-500}{block:Caption}
                            <div class="caption">{Caption}</div>
                        {/block:Caption}
                    </li>
                {/block:Photoset}{block:Quote}
                   <li class="post quote">
                        <i class="fa fa-quote-left"></i>  - {TimeAgo}<br>"{Quote}"

                        {block:Source}
                            <div class="source">{Source}</div>
                        {/block:Source}
                    </li>
                {/block:Quote}{block:Link}
                    <li class="post link">
                    <i class="fa fa-external-link"></i> - {TimeAgo} 
                        <a href="{URL}" class="link" {Target}>{Name}</a>

                        {block:Description}
                            <div class="description">{Description}</div>
                        {/block:Description}
                    </li>
                {/block:Link}{block:Chat}
                    <li class="post chat">
                    <i class="fa fa-comments"></i> - {TimeAgo}
                        {block:Title}
                            <h3><a href="{Permalink}">{Title}</a></h3>
                        {/block:Title}

                        <ul class="chat">
                            {block:Lines}
                                <li class="{Alt} user_{UserNumber}">
                                    {block:Label}
                                        <span class="label">{Label}</span>
                                    {/block:Label}{Line}
                                </li>
                            {/block:Lines}
                        </ul>
                    </li>
                {/block:Chat}{block:Video}
                    <li class="post video">
                    <i class="fa fa-film"></i> - {TimeAgo}
                        {Video-500}{block:Caption}
                            <div class="caption">{Caption}</div>
                        {/block:Caption}
                    </li>
                {/block:Video}{block:Audio}
                    <li class="post audio">
                    <i class="fa fa-music"></i> - {TimeAgo}
                        {AudioEmbed}
                       {AudioPlayer}
                        
                        {block:Caption}
                            <div class="caption">{Caption}</div>
                        {/block:Caption}
                    </li>
                {/block:Audio}
                
                {block:IndexPage} 
                {PostNotes-16}
                {/block:IndexPage}
                
                {/block:Posts}
                {PostNotes-16}
        </ol>
{block:IndexPage} 
{block:PreviousPage}
<a href="{PreviousPage}">&#171; Previous </a> - 
{/block:PreviousPage}
Current page: {CurrentPage}
{block:NextPage}
 - <a href="{NextPage}">Next &#187;</a>
{/block:NextPage}
{/block:IndexPage} 
        
            </div>
<script>
var sPositions = localStorage.positions || "{}",
    positions = JSON.parse(sPositions);
$.each(positions, function (id, pos) {
    $("#" + id).css(pos)
})
$("#window1, #window2, #window3, #window4, #window5").draggable({
    containment: "parent",
    handle: ".windowhandle",
    scroll: false,
    opacity: 0.7,
    stack: "div",
    stop: function (event, ui) {
        positions[this.id] = ui.position
        localStorage.positions = JSON.stringify(positions)
    }
});
</script>
<script>
    $("i.fa.fa-times").click(function(){
    $(this).parent().parent().hide();
})
</script>

<script>
    (function() {
    var highest = 2000;

    $.fn.bringToTop = function() {
        this.css('z-index', ++highest); // increase highest by 1 and set the style
    };
})();

$('#window3').mousedown(function() {
    $("#window3").bringToTop();
});
</script>
        </div>

        
</div>
</body>

</html>


