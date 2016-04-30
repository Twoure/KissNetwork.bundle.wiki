<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
<script language="javascript" type="text/javascript">  

$(document).ready(function () {
     GetLatestReleaseInfo();  
});  


function GetLatestReleaseInfo() {
   $.getJSON("https://api.github.com/repos/Twoure/KissNetwork.bundle/tags").done(function (json) {
        var release = json[0];
        var downloadURL = release.zipball_url;
        $("#kissnetwork-download").attr("href", downloadURL);  
   });    
}  
</script>

<a id='kissnetwork-download' href="">Download latest KissNetwork bundle</a>