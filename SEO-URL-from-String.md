<?php<br />

//Create SEO URL from String<br />

function generateSlug($phrase, $maxLength) { <br />
    $result = strtolower($phrase);<br />
    $result = preg_replace("/[^a-z0-9\s-]/", "", $result);<br />
    $result = trim(preg_replace("/[\s-]+/", " ", $result));<br />
    $result = trim(substr($result, 0, $maxLength));<br />
    $result = preg_replace("/\s/", "-", $result);<br />
    return $result;<br />
}<br />
$title = "A bunch of ()/*++\'#@$&*^!%     invalid URL characters  ";<br />
echo(generateSlug($title));<br />
//Output:<br />
//a-bunch-of-invalid-url-characters<br />
<br /><br />
class SanitizeUrl {<br />
    public static function slug($string, $space="-") {<br />
        $string = utf8_encode($string);<br /><br />
        if (function_exists('iconv')) {<br />
            $string = iconv('UTF-8', 'ASCII//TRANSLIT', $string);<br />
        }<br />
        $string = preg_replace("/[^a-zA-Z0-9 \-]/", "", $string);<br />
        $string = trim(preg_replace("/\\s+/", " ", $string));<br />
        $string = strtolower($string);<br />
        $string = str_replace(" ", $space, $string);<br />
        return $string;<br />
    }<br />
}<br /><br />
$title = 'Thi is a test string with some "strange" chars ò à ù...';<br />
echo SanitizeUrl::slug($title);<br />
//this will output:<br />
//thi-is-a-test-string-with-some-strange-chars-o-a-u<br />
<br /><br />
//This script redirect not unauthorized users, for example during maintenance.Put ip address of authorized users inside the $admin array.<br /><br />

//admins address<br />
$admins = array('97.23.95.1', '192.168.1.74');<br />
//redirect page for unauthorized users<br /><br />
$page = 'http://www.sitename.com/redirectpage.html';<br />
 
//////////////////////////////////////////////////////////////////////////<br />
//user ip address<br />
$user = $_SERVER['REMOTE_ADDR'];<br />
//user will be redirect to $page if its ip isn't in the $admin array<br />
//var_dump(array_search($user, $admin));<br />
if(array_search($user, $admins) === FALSE) <br /><br />
{<br />
  header('Location: ' . $page);<br />
}<br />