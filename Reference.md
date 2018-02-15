Nothing yet.## Table of contents

- [\Polyfony\Router](#class-polyfonyrouter)
- [\Polyfony\Security](#class-polyfonysecurity)
- [\Polyfony\Exception](#class-polyfonyexception)
- [\Polyfony\Response](#class-polyfonyresponse)
- [\Polyfony\Thumbnail](#class-polyfonythumbnail)
- [\Polyfony\Notice](#class-polyfonynotice)
- [\Polyfony\Route](#class-polyfonyroute)
- [\Polyfony\Locales](#class-polyfonylocales)
- [\Polyfony\Bundles](#class-polyfonybundles)
- [\Polyfony\Format](#class-polyfonyformat)
- [\Polyfony\Mail](#class-polyfonymail)
- [\Polyfony\Keys](#class-polyfonykeys)
- [\Polyfony\Filesystem](#class-polyfonyfilesystem)
- [\Polyfony\Query](#class-polyfonyquery)
- [\Polyfony\Front](#class-polyfonyfront)
- [\Polyfony\Request](#class-polyfonyrequest)
- [\Polyfony\Profiler](#class-polyfonyprofiler)
- [\Polyfony\Cache](#class-polyfonycache)
- [\Polyfony\Record](#class-polyfonyrecord)
- [\Polyfony\Database](#class-polyfonydatabase)
- [\Polyfony\Element](#class-polyfonyelement)
- [\Polyfony\Config](#class-polyfonyconfig)
- [\Polyfony\Form](#class-polyfonyform)
- [\Polyfony\HttpRequest](#class-polyfonyhttprequest)
- [\Polyfony\Controller](#class-polyfonycontroller)
- [\Polyfony\Logger](#class-polyfonylogger)
- [\Polyfony\Uploader](#class-polyfonyuploader)
- [\Polyfony\Form\Token](#class-polyfonyformtoken)
- [\Polyfony\Notice\Success](#class-polyfonynoticesuccess)
- [\Polyfony\Notice\Danger](#class-polyfonynoticedanger)
- [\Polyfony\Notice\Warning](#class-polyfonynoticewarning)
- [\Polyfony\Store\Cookie](#class-polyfonystorecookie)
- [\Polyfony\Store\Session](#class-polyfonystoresession)
- [\Polyfony\Store\StoreInterface (interface)](#interface-polyfonystorestoreinterface)
- [\Polyfony\Store\Filesystem](#class-polyfonystorefilesystem)
- [\Polyfony\Store\Request](#class-polyfonystorerequest)
- [\Polyfony\Store\Database](#class-polyfonystoredatabase)
- [\Polyfony\Store\Memcache](#class-polyfonystorememcache)

<hr />

### Class: \Polyfony\Router

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>addRoute(</strong><em>\string</em> <strong>$route_name=null</strong>)</strong> : <em>void</em> |
| public static | <strong>delete(</strong><em>\string</em> <strong>$url</strong>, <em>\string</em> <strong>$to</strong>, <em>mixed</em> <strong>$route_name=null</strong>)</strong> : <em>void</em> |
| public static | <strong>forward(</strong><em>[\Polyfony\Route](#class-polyfonyroute)</em> <strong>$route</strong>)</strong> : <em>void</em> |
| public static | <strong>get(</strong><em>\string</em> <strong>$url</strong>, <em>\string</em> <strong>$to</strong>, <em>mixed</em> <strong>$route_name=null</strong>)</strong> : <em>mixed</em> |
| public static | <strong>getCurrentRoute()</strong> : <em>mixed</em> |
| public static | <strong>getRoute(</strong><em>\string</em> <strong>$route_name</strong>)</strong> : <em>mixed</em> |
| public static | <strong>hasRoute(</strong><em>\string</em> <strong>$route_name</strong>)</strong> : <em>bool</em> |
| public static | <strong>includeBundlesRoutes(</strong><em>mixed</em> <strong>$bundles_routes_files</strong>)</strong> : <em>void</em> |
| public static | <strong>init()</strong> : <em>void</em> |
| public static | <strong>map(</strong><em>\string</em> <strong>$url=null</strong>, <em>\string</em> <strong>$to</strong>, <em>\string</em> <strong>$route_name=null</strong>, <em>\string</em> <strong>$method=null</strong>)</strong> : <em>void</em> |
| public static | <strong>post(</strong><em>\string</em> <strong>$url</strong>, <em>\string</em> <strong>$to</strong>, <em>mixed</em> <strong>$route_name=null</strong>)</strong> : <em>void</em> |
| public static | <strong>put(</strong><em>\string</em> <strong>$url</strong>, <em>\string</em> <strong>$to</strong>, <em>mixed</em> <strong>$route_name=null</strong>)</strong> : <em>void</em> |
| public static | <strong>redirect(</strong><em>\string</em> <strong>$source_url</strong>, <em>\string</em> <strong>$redirection_url</strong>, <em>\integer</em> <strong>$status_code=301</strong>)</strong> : <em>void</em> |
| public static | <strong>reverse(</strong><em>\string</em> <strong>$route_name</strong>, <em>array</em> <strong>$parameters=array()</strong>, <em>\boolean</em> <strong>$absolute=false</strong>, <em>\boolean</em> <strong>$force_tls=false</strong>)</strong> : <em>string</em><br /><em>Reverse the router. Make a URL out of a route name and parameters, rather than parsing one. Note that this function does not care about URL paths!</em> |
| public static | <strong>route()</strong> : <em>void</em> |
| public static | <strong>setCurrentRoute(</strong><em>[\Polyfony\Route](#class-polyfonyroute)</em> <strong>$route</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Security

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>disconnect()</strong> : <em>void</em> |
| public static | <strong>enforce(</strong><em>\string</em> <strong>$module=null</strong>, <em>\integer</em> <strong>$level=null</strong>)</strong> : <em>void</em> |
| public static | <strong>get(</strong><em>\string</em> <strong>$credential</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed</em> |
| public static | <strong>getPassword(</strong><em>\string</em> <strong>$string</strong>)</strong> : <em>mixed</em> |
| public static | <strong>hasLevel(</strong><em>\integer</em> <strong>$level=null</strong>)</strong> : <em>bool</em> |
| public static | <strong>hasModule(</strong><em>\string</em> <strong>$module=null</strong>)</strong> : <em>bool</em> |
| public static | <strong>isAuthenticated()</strong> : <em>bool</em> |
| protected static | <strong>authenticate()</strong> : <em>void</em> |
| protected static | <strong>getSignature(</strong><em>mixed</em> <strong>$mixed</strong>)</strong> : <em>mixed</em> |
| protected static | <strong>login()</strong> : <em>void</em> |
| protected static | <strong>match(</strong><em>\Models\Accounts</em> <strong>$account</strong>)</strong> : <em>void</em> |
| protected static | <strong>refuse(</strong><em>\string</em> <strong>$message=`'Forbidden'`</strong>, <em>\integer</em> <strong>$code=403</strong>, <em>\boolean</em> <strong>$logout=false</strong>, <em>\boolean</em> <strong>$redirect=true</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Exception

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__toString()</strong> : <em>void</em> |
| public static | <strong>catchErrorException(</strong><em>mixed</em> <strong>$severity</strong>, <em>mixed</em> <strong>$message</strong>, <em>mixed</em> <strong>$filename</strong>, <em>mixed</em> <strong>$lineno</strong>)</strong> : <em>void</em> |
| public static | <strong>catchException(</strong><em>mixed</em> <strong>$exception</strong>)</strong> : <em>void</em> |
| public static | <strong>init()</strong> : <em>void</em> |

*This class extends \Exception*

*This class implements \Throwable*

<hr />

### Class: \Polyfony\Response

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>clean()</strong> : <em>void</em> |
| public static | <strong>disableBrowserCache()</strong> : <em>void</em> |
| public static | <strong>download(</strong><em>mixed</em> <strong>$file_name</strong>)</strong> : <em>void</em> |
| public static | <strong>enableOutputCache(</strong><em>mixed</em> <strong>$hours=24</strong>)</strong> : <em>void</em> |
| public static | <strong>getCharset()</strong> : <em>mixed</em> |
| public static | <strong>getStatus()</strong> : <em>mixed</em> |
| public static | <strong>getType()</strong> : <em>mixed</em> |
| public static | <strong>init()</strong> : <em>void</em> |
| public static | <strong>render()</strong> : <em>void</em> |
| public static | <strong>set(</strong><em>array</em> <strong>$array</strong>)</strong> : <em>void</em> |
| public static | <strong>setAssets(</strong><em>\string</em> <strong>$type</strong>, <em>mixed</em> <strong>$assets</strong>)</strong> : <em>void</em> |
| public static | <strong>setCharset(</strong><em>\string</em> <strong>$charset</strong>)</strong> : <em>void</em> |
| public static | <strong>setContent(</strong><em>mixed</em> <strong>$content</strong>)</strong> : <em>void</em> |
| public static | <strong>setHeaders(</strong><em>array</em> <strong>$headers</strong>)</strong> : <em>void</em> |
| public static | <strong>setMetas(</strong><em>array</em> <strong>$metas</strong>, <em>bool</em> <strong>$replace=false</strong>)</strong> : <em>void</em> |
| public static | <strong>setRedirect(</strong><em>\string</em> <strong>$url</strong>, <em>\integer</em> <strong>$delay</strong>)</strong> : <em>void</em> |
| public static | <strong>setStatus(</strong><em>\integer</em> <strong>$code</strong>)</strong> : <em>void</em> |
| public static | <strong>setType(</strong><em>\string</em> <strong>$type</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Thumbnail

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct()</strong> : <em>void</em> |
| public | <strong>destination(</strong><em>mixed</em> <strong>$path</strong>, <em>bool</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public | <strong>error()</strong> : <em>void</em> |
| public | <strong>execute()</strong> : <em>void</em> |
| public | <strong>infos()</strong> : <em>void</em> |
| public | <strong>quality(</strong><em>mixed</em> <strong>$quality</strong>)</strong> : <em>void</em> |
| public | <strong>size(</strong><em>mixed</em> <strong>$pixels</strong>)</strong> : <em>void</em> |
| public | <strong>source(</strong><em>mixed</em> <strong>$path</strong>, <em>bool</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public | <strong>type(</strong><em>mixed</em> <strong>$mimetype</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Notice

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>mixed</em> <strong>$message</strong>, <em>mixed</em> <strong>$title=null</strong>)</strong> : <em>void</em> |
| public | <strong>__toString()</strong> : <em>void</em> |
| public | <strong>getHtml()</strong> : <em>mixed</em> |
| public | <strong>getMessage(</strong><em>bool</em> <strong>$safe=true</strong>)</strong> : <em>mixed</em> |
| public | <strong>getTitle(</strong><em>bool</em> <strong>$safe=true</strong>)</strong> : <em>mixed</em> |

<hr />

### Class: \Polyfony\Route

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>\string</em> <strong>$name=null</strong>)</strong> : <em>void</em> |
| public | <strong>delete()</strong> : <em>void</em> |
| public | <strong>destination(</strong><em>\string</em> <strong>$bundle</strong>, <em>\string</em> <strong>$controller=null</strong>, <em>\string</em> <strong>$action=null</strong>)</strong> : <em>void</em> |
| public | <strong>get()</strong> : <em>mixed</em> |
| public | <strong>method(</strong><em>\string</em> <strong>$method=null</strong>)</strong> : <em>void</em> |
| public | <strong>post()</strong> : <em>void</em> |
| public | <strong>put()</strong> : <em>void</em> |
| public | <strong>restrict(</strong><em>array</em> <strong>$restrictions</strong>)</strong> : <em>void</em> |
| public | <strong>to(</strong><em>mixed</em> <strong>$merged_destination</strong>)</strong> : <em>void</em> |
| public | <strong>trigger(</strong><em>\string</em> <strong>$trigger</strong>)</strong> : <em>void</em> |
| public | <strong>url(</strong><em>\string</em> <strong>$url=null</strong>)</strong> : <em>void</em> |
| public | <strong>where(</strong><em>array</em> <strong>$restrictions</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Locales

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>mixed</em> <strong>$key</strong>, <em>mixed</em> <strong>$language=null</strong>)</strong> : <em>mixed</em> |
| public static | <strong>getLanguage()</strong> : <em>mixed</em> |
| public static | <strong>init()</strong> : <em>void</em> |
| public static | <strong>setLanguage(</strong><em>mixed</em> <strong>$language</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Bundles

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>getAvailable()</strong> : <em>mixed</em> |
| public static | <strong>getLocales(</strong><em>\string</em> <strong>$bundle</strong>)</strong> : <em>mixed</em> |
| public static | <strong>init()</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Format

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>amount(</strong><em>mixed</em> <strong>$integer</strong>, <em>mixed</em> <strong>$precision=1</strong>)</strong> : <em>void</em> |
| public static | <strong>csv(</strong><em>array</em> <strong>$array</strong>, <em>\string</em> <strong>$separator=`'	'`</strong>, <em>\string</em> <strong>$encapsulate_cells=`'"'`</strong>)</strong> : <em>void</em> |
| public static | <strong>date(</strong><em>mixed</em> <strong>$timestamp</strong>)</strong> : <em>void</em> |
| public static | <strong>duration(</strong><em>mixed</em> <strong>$seconds</strong>, <em>mixed</em> <strong>$precision</strong>)</strong> : <em>void</em> |
| public static | <strong>float(</strong><em>mixed</em> <strong>$value</strong>, <em>mixed</em> <strong>$precision=2</strong>)</strong> : <em>void</em> |
| public static | <strong>fsSafe(</strong><em>mixed</em> <strong>$string</strong>)</strong> : <em>void</em> |
| public static | <strong>htmlSafe(</strong><em>mixed</em> <strong>$string</strong>)</strong> : <em>void</em> |
| public static | <strong>integer(</strong><em>mixed</em> <strong>$value</strong>)</strong> : <em>void</em> |
| public static | <strong>jsSafe(</strong><em>mixed</em> <strong>$string</strong>)</strong> : <em>void</em> |
| public static | <strong>link(</strong><em>\string</em> <strong>$string</strong>, <em>\string</em> <strong>$url=`'#'`</strong>, <em>array</em> <strong>$attributes=array()</strong>)</strong> : <em>void</em> |
| public static | <strong>minify(</strong><em>mixed</em> <strong>$string</strong>)</strong> : <em>void</em> |
| public static | <strong>phone(</strong><em>mixed</em> <strong>$phone</strong>)</strong> : <em>void</em> |
| public static | <strong>size(</strong><em>mixed</em> <strong>$integer</strong>, <em>mixed</em> <strong>$precision=1</strong>)</strong> : <em>void</em> |
| public static | <strong>slug(</strong><em>mixed</em> <strong>$string</strong>)</strong> : <em>void</em> |
| public static | <strong>truncate(</strong><em>mixed</em> <strong>$string</strong>, <em>mixed</em> <strong>$length=16</strong>)</strong> : <em>void</em> |
| public static | <strong>wrap(</strong><em>mixed</em> <strong>$text</strong>, <em>mixed</em> <strong>$phrase</strong>, <em>string</em> <strong>$wrapper=`'<strong class="highlight">\1</strong>'`</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Mail

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct()</strong> : <em>void</em> |
| public | <strong>bcc(</strong><em>mixed</em> <strong>$mail</strong>, <em>mixed</em> <strong>$name=null</strong>)</strong> : <em>void</em> |
| public | <strong>body(</strong><em>mixed</em> <strong>$body</strong>, <em>bool</em> <strong>$replace=false</strong>)</strong> : <em>void</em> |
| public | <strong>cc(</strong><em>mixed</em> <strong>$mail</strong>, <em>mixed</em> <strong>$name=null</strong>)</strong> : <em>void</em> |
| public | <strong>charset(</strong><em>mixed</em> <strong>$charset</strong>)</strong> : <em>void</em> |
| public | <strong>error()</strong> : <em>void</em> |
| public | <strong>file(</strong><em>mixed</em> <strong>$file_path</strong>, <em>string</em> <strong>$file_name=`''`</strong>)</strong> : <em>void</em> |
| public | <strong>format(</strong><em>mixed</em> <strong>$format</strong>)</strong> : <em>void</em> |
| public | <strong>from(</strong><em>mixed</em> <strong>$mail</strong>, <em>mixed</em> <strong>$name</strong>)</strong> : <em>void</em> |
| public | <strong>send(</strong><em>bool</em> <strong>$save=false</strong>)</strong> : <em>void</em> |
| public | <strong>set(</strong><em>mixed</em> <strong>$key</strong>, <em>string</em> <strong>$value=`''`</strong>, <em>bool</em> <strong>$escape_html=true</strong>)</strong> : <em>void</em> |
| public | <strong>smtp(</strong><em>string</em> <strong>$host=`''`</strong>, <em>string</em> <strong>$user=`''`</strong>, <em>string</em> <strong>$pass=`''`</strong>)</strong> : <em>void</em> |
| public | <strong>subject(</strong><em>mixed</em> <strong>$subject</strong>, <em>bool</em> <strong>$replace=false</strong>)</strong> : <em>void</em> |
| public | <strong>template(</strong><em>mixed</em> <strong>$template_path</strong>)</strong> : <em>void</em> |
| public | <strong>title(</strong><em>mixed</em> <strong>$title</strong>)</strong> : <em>void</em> |
| public | <strong>to(</strong><em>mixed</em> <strong>$mail</strong>, <em>mixed</em> <strong>$name=null</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Keys

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>compare(</strong><em>mixed</em> <strong>$key=null</strong>, <em>mixed</em> <strong>$mixed=null</strong>)</strong> : <em>void</em> |
| public static | <strong>generate(</strong><em>mixed</em> <strong>$mixed=null</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Filesystem

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>chmod(</strong><em>\string</em> <strong>$path</strong>, <em>\string</em> <strong>$mask</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>chown(</strong><em>\string</em> <strong>$path</strong>, <em>\string</em> <strong>$user</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>chroot(</strong><em>\string</em> <strong>$path=`'/'`</strong>, <em>\boolean</em> <strong>$override=false</strong>)</strong> : <em>void</em> |
| public static | <strong>copy(</strong><em>\string</em> <strong>$source_path</strong>, <em>\string</em> <strong>$destination_path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>exists(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>get(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>mixed</em> |
| public static | <strong>info(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>isDirectory(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>bool</em> |
| public static | <strong>isFile(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>bool</em> |
| public static | <strong>isNormalName(</strong><em>\string</em> <strong>$string</strong>)</strong> : <em>bool</em> |
| public static | <strong>isSymbolic(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>bool</em> |
| public static | <strong>isWritable(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>bool</em> |
| public static | <strong>ls(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>mkdir(</strong><em>\string</em> <strong>$path</strong>, <em>\string</em> <strong>$mask=`'0777'`</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>put(</strong><em>\string</em> <strong>$path</strong>, <em>mixed</em> <strong>$content=null</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>remove(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>symlink(</strong><em>\string</em> <strong>$existing_file</strong>, <em>\string</em> <strong>$link</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>touch(</strong><em>\string</em> <strong>$path</strong>, <em>\integer</em> <strong>$timestamp=null</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public static | <strong>type(</strong><em>\string</em> <strong>$path</strong>, <em>\boolean</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Query

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$quote=`''`</strong>)</strong> : <em>void</em> |
| public | <strong>addAnd()</strong> : <em>void</em> |
| public | <strong>addOr()</strong> : <em>void</em> |
| public static | <strong>convert(</strong><em>mixed</em> <strong>$column</strong>, <em>mixed</em> <strong>$value</strong>)</strong> : <em>void</em> |
| public | <strong>delete()</strong> : <em>void</em> |
| public | <strong>execute()</strong> : <em>void</em> |
| public | <strong>first()</strong> : <em>void</em> |
| public | <strong>from(</strong><em>mixed</em> <strong>$table</strong>)</strong> : <em>void</em> |
| public | <strong>groupBy(</strong><em>mixed</em> <strong>$columns</strong>)</strong> : <em>void</em> |
| public | <strong>insert(</strong><em>mixed</em> <strong>$columns_and_values</strong>)</strong> : <em>void</em> |
| public | <strong>into(</strong><em>mixed</em> <strong>$table</strong>)</strong> : <em>void</em> |
| public | <strong>join(</strong><em>mixed</em> <strong>$table</strong>, <em>mixed</em> <strong>$match</strong>, <em>mixed</em> <strong>$against</strong>)</strong> : <em>void</em> |
| public | <strong>leftJoin(</strong><em>mixed</em> <strong>$table</strong>, <em>mixed</em> <strong>$match</strong>, <em>mixed</em> <strong>$against</strong>)</strong> : <em>void</em> |
| public | <strong>limitTo(</strong><em>mixed</em> <strong>$from</strong>, <em>mixed</em> <strong>$until</strong>)</strong> : <em>void</em> |
| public | <strong>object(</strong><em>mixed</em> <strong>$class</strong>)</strong> : <em>void</em> |
| public | <strong>orderBy(</strong><em>mixed</em> <strong>$columns_and_direction</strong>)</strong> : <em>void</em> |
| public | <strong>query(</strong><em>mixed</em> <strong>$query</strong>, <em>mixed</em> <strong>$values=null</strong>, <em>mixed</em> <strong>$table=null</strong>)</strong> : <em>void</em> |
| public | <strong>rightJoin(</strong><em>mixed</em> <strong>$table</strong>, <em>mixed</em> <strong>$match</strong>, <em>mixed</em> <strong>$against</strong>)</strong> : <em>void</em> |
| public | <strong>select(</strong><em>mixed</em> <strong>$array=null</strong>)</strong> : <em>void</em> |
| public | <strong>set(</strong><em>mixed</em> <strong>$columns_and_values</strong>)</strong> : <em>void</em> |
| public | <strong>update(</strong><em>mixed</em> <strong>$table</strong>)</strong> : <em>void</em> |
| public | <strong>where(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |
| public | <strong>whereBetween(</strong><em>mixed</em> <strong>$column</strong>, <em>mixed</em> <strong>$lower</strong>, <em>mixed</em> <strong>$higher</strong>)</strong> : <em>void</em> |
| public | <strong>whereContains(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |
| public | <strong>whereEmpty(</strong><em>mixed</em> <strong>$column</strong>)</strong> : <em>void</em> |
| public | <strong>whereEndsWith(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |
| public | <strong>whereHigherThan(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |
| public | <strong>whereLowerThan(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |
| public | <strong>whereMatch(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |
| public | <strong>whereNot(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |
| public | <strong>whereNotEmpty(</strong><em>mixed</em> <strong>$column</strong>)</strong> : <em>void</em> |
| public | <strong>whereNotNull(</strong><em>mixed</em> <strong>$column</strong>)</strong> : <em>void</em> |
| public | <strong>whereNull(</strong><em>mixed</em> <strong>$column</strong>)</strong> : <em>void</em> |
| public | <strong>whereStartsWith(</strong><em>mixed</em> <strong>$conditions</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Front

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct()</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Request

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>argv(</strong><em>\string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed</em><br /><em>Get a single argv variable.</em> |
| public static | <strong>files(</strong><em>\string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed</em><br /><em>Get a single FILES variable.</em> |
| public static | <strong>get(</strong><em>\string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed</em><br /><em>Get a single GET variable.</em> |
| public static | <strong>getMethod()</strong> : <em>mixed</em> |
| public static | <strong>getPort()</strong> : <em>mixed</em> |
| public static | <strong>getProtocol()</strong> : <em>mixed</em> |
| public static | <strong>getSignature()</strong> : <em>mixed</em> |
| public static | <strong>getUrl()</strong> : <em>mixed</em> |
| public static | <strong>header(</strong><em>\string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed</em><br /><em>Get a single Header variable.</em> |
| public static | <strong>init()</strong> : <em>void</em> |
| public static | <strong>isAjax()</strong> : <em>boolean</em><br /><em>Check whether the users request was a standard request, or via Ajax.</em> |
| public static | <strong>isCli()</strong> : <em>boolean</em><br /><em>Check if the request is done in command line interface.</em> |
| public static | <strong>isDelete()</strong> : <em>boolean</em><br /><em>Check if the request is a DELETE.</em> |
| public static | <strong>isGet()</strong> : <em>boolean</em><br /><em>Check if the request is a GET.</em> |
| public static | <strong>isPost()</strong> : <em>boolean</em><br /><em>Check if the request is a POST.</em> |
| public static | <strong>isPut()</strong> : <em>boolean</em><br /><em>Check if the request is a PUT.</em> |
| public static | <strong>isSecure()</strong> : <em>boolean</em><br /><em>Check if the request is secured.</em> |
| public static | <strong>post(</strong><em>\string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed</em><br /><em>Get a single POST variable.</em> |
| public static | <strong>server(</strong><em>\string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$default=null</strong>)</strong> : <em>mixed</em><br /><em>Get a single SERVER variable.</em> |
| public static | <strong>setUrlParameter(</strong><em>\string</em> <strong>$key</strong>, <em>mixed</em> <strong>$value=null</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Profiler

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>getArray()</strong> : <em>mixed</em> |
| public static | <strong>getData()</strong> : <em>mixed</em> |
| public static | <strong>getHtml()</strong> : <em>mixed</em> |
| public static | <strong>init()</strong> : <em>void</em> |
| public static | <strong>setMarker(</strong><em>mixed</em> <strong>$name</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Cache

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>\string</em> <strong>$variable</strong>)</strong> : <em>mixed</em> |
| public static | <strong>has(</strong><em>\string</em> <strong>$variable</strong>)</strong> : <em>bool</em> |
| public static | <strong>put(</strong><em>\string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value=null</strong>, <em>bool</em> <strong>$overwrite=false</strong>, <em>bool</em> <strong>$lifetime=false</strong>)</strong> : <em>void</em> |
| public static | <strong>remove(</strong><em>\string</em> <strong>$variable</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Record

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__clone()</strong> : <em>void</em> |
| public | <strong>__construct(</strong><em>mixed</em> <strong>$table=null</strong>, <em>mixed</em> <strong>$conditions=null</strong>)</strong> : <em>void</em> |
| public | <strong>__toArray(</strong><em>bool</em> <strong>$raw=false</strong>, <em>bool</em> <strong>$altered=false</strong>)</strong> : <em>void</em> |
| public | <strong>__toString()</strong> : <em>void</em> |
| public | <strong>checkbox(</strong><em>mixed</em> <strong>$column</strong>, <em>array</em> <strong>$options=array()</strong>)</strong> : <em>void</em> |
| public | <strong>delete()</strong> : <em>void</em> |
| public | <strong>get(</strong><em>mixed</em> <strong>$column</strong>, <em>bool</em> <strong>$raw=false</strong>)</strong> : <em>mixed</em> |
| public | <strong>input(</strong><em>mixed</em> <strong>$column</strong>, <em>array</em> <strong>$options=array()</strong>)</strong> : <em>void</em> |
| public | <strong>save()</strong> : <em>void</em> |
| public | <strong>select(</strong><em>mixed</em> <strong>$column</strong>, <em>array</em> <strong>$list=array()</strong>, <em>array</em> <strong>$options=array()</strong>)</strong> : <em>void</em> |
| public | <strong>set(</strong><em>mixed</em> <strong>$column_or_array</strong>, <em>mixed</em> <strong>$value=null</strong>)</strong> : <em>void</em> |
| public | <strong>textarea(</strong><em>mixed</em> <strong>$column</strong>, <em>array</em> <strong>$options=array()</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Database

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>configure(</strong><em>\string</em> <strong>$driver</strong>, <em>\string</em> <strong>$database</strong>, <em>\string</em> <strong>$hostname=null</strong>, <em>\string</em> <strong>$username=null</strong>, <em>\string</em> <strong>$password=null</strong>, <em>\string</em> <strong>$before=null</strong>)</strong> : <em>void</em> |
| public static | <strong>connect()</strong> : <em>void</em> |
| public static | <strong>describe(</strong><em>\string</em> <strong>$table</strong>)</strong> : <em>void</em> |
| public static | <strong>handle()</strong> : <em>void</em> |
| public static | <strong>query()</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Element

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>\string</em> <strong>$type=`'div'`</strong>, <em>array</em> <strong>$options=null</strong>)</strong> : <em>void</em> |
| public | <strong>__toString()</strong> : <em>void</em> |
| public | <strong>adopt(</strong><em>mixed</em> <strong>$child</strong>, <em>bool</em> <strong>$before=false</strong>)</strong> : <em>void</em> |
| public | <strong>set(</strong><em>mixed</em> <strong>$attribute</strong>, <em>mixed</em> <strong>$value=null</strong>)</strong> : <em>void</em> |
| public | <strong>setHtml(</strong><em>\string</em> <strong>$html=null</strong>, <em>\boolean</em> <strong>$append=true</strong>)</strong> : <em>void</em> |
| public | <strong>setText(</strong><em>\string</em> <strong>$text=null</strong>, <em>\boolean</em> <strong>$append=true</strong>)</strong> : <em>void</em> |
| public | <strong>setValue(</strong><em>mixed</em> <strong>$value=null</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Config

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>\string</em> <strong>$group</strong>, <em>mixed</em> <strong>$key=null</strong>)</strong> : <em>mixed</em> |
| public static | <strong>includeBundlesConfigs(</strong><em>mixed</em> <strong>$bundles_configuration_files</strong>)</strong> : <em>void</em> |
| public static | <strong>init()</strong> : <em>void</em> |
| public static | <strong>isDev()</strong> : <em>bool</em> |
| public static | <strong>isProd()</strong> : <em>bool</em> |
| public static | <strong>set(</strong><em>\string</em> <strong>$group</strong>, <em>mixed</em> <strong>$key</strong>, <em>mixed</em> <strong>$value=null</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Form

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>checkbox(</strong><em>\string</em> <strong>$name</strong>, <em>\boolean</em> <strong>$checked=false</strong>, <em>array</em> <strong>$attributes=array()</strong>)</strong> : <em>void</em> |
| public static | <strong>input(</strong><em>\string</em> <strong>$name</strong>, <em>string</em> <strong>$value=`''`</strong>, <em>array</em> <strong>$attributes=array()</strong>)</strong> : <em>void</em> |
| public static | <strong>radio(</strong><em>\string</em> <strong>$name</strong>, <em>mixed</em> <strong>$value</strong>, <em>\boolean</em> <strong>$checked=false</strong>, <em>array</em> <strong>$attributes=array()</strong>)</strong> : <em>void</em> |
| public static | <strong>select(</strong><em>\string</em> <strong>$name</strong>, <em>array</em> <strong>$options=array()</strong>, <em>mixed</em> <strong>$value=null</strong>, <em>array</em> <strong>$attributes=array()</strong>)</strong> : <em>void</em> |
| public static | <strong>textarea(</strong><em>\string</em> <strong>$name</strong>, <em>string</em> <strong>$value=`''`</strong>, <em>array</em> <strong>$attributes=array()</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\HttpRequest

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct(</strong><em>string</em> <strong>$url=`'/'`</strong>, <em>string</em> <strong>$method=`'GET'`</strong>, <em>mixed</em> <strong>$timeout=60</strong>, <em>mixed</em> <strong>$retry=3</strong>)</strong> : <em>void</em> |
| public | <strong>cookie(</strong><em>mixed</em> <strong>$key</strong>, <em>mixed</em> <strong>$value</strong>)</strong> : <em>void</em> |
| public | <strong>data(</strong><em>mixed</em> <strong>$key</strong>, <em>mixed</em> <strong>$value=null</strong>)</strong> : <em>void</em> |
| public | <strong>file(</strong><em>mixed</em> <strong>$key</strong>, <em>mixed</em> <strong>$path</strong>)</strong> : <em>void</em> |
| public | <strong>get()</strong> : <em>mixed</em> |
| public | <strong>getBody(</strong><em>bool</em> <strong>$raw=false</strong>)</strong> : <em>mixed</em> |
| public | <strong>getHeader(</strong><em>mixed</em> <strong>$key</strong>)</strong> : <em>mixed</em> |
| public | <strong>getStatus()</strong> : <em>mixed</em> |
| public | <strong>getType()</strong> : <em>mixed</em> |
| public | <strong>method(</strong><em>mixed</em> <strong>$method</strong>)</strong> : <em>void</em> |
| public | <strong>post()</strong> : <em>void</em> |
| public | <strong>send()</strong> : <em>void</em> |
| public | <strong>timeout(</strong><em>mixed</em> <strong>$seconds</strong>)</strong> : <em>void</em> |
| public | <strong>url(</strong><em>mixed</em> <strong>$url</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Controller

| Visibility | Function |
|:-----------|:---------|
| public | <strong>defaultAction()</strong> : <em>void</em> |
| public | <strong>forward(</strong><em>\string</em> <strong>$controller</strong>, <em>mixed</em> <strong>$action=null</strong>)</strong> : <em>void</em> |
| public | <strong>indexAction()</strong> : <em>void</em> |
| public | <strong>postAction()</strong> : <em>void</em> |
| public | <strong>preAction()</strong> : <em>void</em> |
| public | <strong>view(</strong><em>\string</em> <strong>$view_name</strong>, <em>mixed</em> <strong>$bundle=null</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Logger

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>critical(</strong><em>mixed</em> <strong>$message=null</strong>)</strong> : <em>void</em> |
| public static | <strong>info(</strong><em>mixed</em> <strong>$message=null</strong>)</strong> : <em>void</em> |
| public static | <strong>notice(</strong><em>mixed</em> <strong>$message=null</strong>)</strong> : <em>void</em> |
| public static | <strong>warning(</strong><em>mixed</em> <strong>$message=null</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Uploader

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct()</strong> : <em>void</em> |
| public | <strong>destination(</strong><em>mixed</em> <strong>$path</strong>, <em>bool</em> <strong>$override_chroot=false</strong>)</strong> : <em>void</em> |
| public | <strong>error()</strong> : <em>void</em> |
| public | <strong>execute()</strong> : <em>void</em> |
| public | <strong>infos()</strong> : <em>void</em> |
| public | <strong>limitSize(</strong><em>mixed</em> <strong>$max</strong>)</strong> : <em>void</em> |
| public | <strong>limitTypes(</strong><em>mixed</em> <strong>$allowed</strong>)</strong> : <em>void</em> |
| public | <strong>name()</strong> : <em>void</em> |
| public | <strong>source(</strong><em>mixed</em> <strong>$path</strong>, <em>bool</em> <strong>$override_chroot=true</strong>)</strong> : <em>void</em> |

<hr />

### Class: \Polyfony\Form\Token

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__construct()</strong> : <em>void</em> |
| public | <strong>__toString()</strong> : <em>void</em> |
| public static | <strong>enforce()</strong> : <em>void</em> |
| public | <strong>getValue()</strong> : <em>mixed</em> |

<hr />

### Class: \Polyfony\Notice\Success

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__toString()</strong> : <em>void</em> |

*This class extends [\Polyfony\Notice](#class-polyfonynotice)*

<hr />

### Class: \Polyfony\Notice\Danger

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__toString()</strong> : <em>void</em> |

*This class extends [\Polyfony\Notice](#class-polyfonynotice)*

<hr />

### Class: \Polyfony\Notice\Warning

| Visibility | Function |
|:-----------|:---------|
| public | <strong>__toString()</strong> : <em>void</em> |

*This class extends [\Polyfony\Notice](#class-polyfonynotice)*

<hr />

### Class: \Polyfony\Store\Cookie

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>string</em> <strong>$variable</strong>, <em>bool</em> <strong>$raw=false</strong>)</strong> : <em>mixed</em><br /><em>Return the variable's value from the store.</em> |
| public static | <strong>has(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable exists or not.</em><br /><em>Check whether the variable exists in the store.</em> |
| public static | <strong>put(</strong><em>string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value</strong>, <em>bool/boolean</em> <strong>$overwrite=false</strong>, <em>mixed</em> <strong>$lifetime=null</strong>)</strong> : <em>boolean If we managed to store the variable.</em><br /><em>Store a variable for use.</em> |
| public static | <strong>remove(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>void</em><br /><em>Remove the variable in the store.</em> |

*This class implements [\Polyfony\Store\StoreInterface](#interface-polyfonystorestoreinterface)*

<hr />

### Class: \Polyfony\Store\Session

> Stores data for a user session.

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>mixed</em><br /><em>Return the variable's value from the store.</em> |
| public static | <strong>has(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable exists or not.</em><br /><em>Check whether the variable exists in the store.</em> |
| public static | <strong>put(</strong><em>string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value</strong>, <em>bool/boolean</em> <strong>$overwrite=false</strong>)</strong> : <em>boolean If we managed to store the variable.</em><br /><em>Store a variable for use.</em> |
| public static | <strong>remove(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable was removed successfully.</em><br /><em>Remove the variable in the store.</em> |

*This class implements [\Polyfony\Store\StoreInterface](#interface-polyfonystorestoreinterface)*

<hr />

### Interface: \Polyfony\Store\StoreInterface

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>mixed</em><br /><em>Return the variable's value from the store.</em> |
| public static | <strong>has(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable exists or not.</em><br /><em>Check whether the variable exists in the store.</em> |
| public static | <strong>put(</strong><em>string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value</strong>, <em>boolean</em> <strong>$overwrite</strong>)</strong> : <em>boolean If we managed to store the variable.</em><br /><em>Store a variable for use.</em> |
| public static | <strong>remove(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable was removed successfully.</em><br /><em>Remove the variable in the store.</em> |

<hr />

### Class: \Polyfony\Store\Filesystem

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>mixed</em> <strong>$variable</strong>)</strong> : <em>mixed</em> |
| public static | <strong>has(</strong><em>mixed</em> <strong>$variable</strong>)</strong> : <em>bool</em> |
| public static | <strong>put(</strong><em>mixed</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value=null</strong>, <em>bool</em> <strong>$overwrite=false</strong>)</strong> : <em>void</em> |
| public static | <strong>remove(</strong><em>mixed</em> <strong>$variable</strong>)</strong> : <em>void</em> |

*This class implements [\Polyfony\Store\StoreInterface](#interface-polyfonystorestoreinterface)*

<hr />

### Class: \Polyfony\Store\Request

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>mixed</em><br /><em>Return the variable's value from the store.</em> |
| public static | <strong>has(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable exists or not.</em><br /><em>Check whether the variable exists in the store.</em> |
| public static | <strong>put(</strong><em>string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value</strong>, <em>bool/boolean</em> <strong>$overwrite=false</strong>)</strong> : <em>boolean If we managed to store the variable.</em><br /><em>Store a variable for use.</em> |
| public static | <strong>remove(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable was removed successfully.</em><br /><em>Remove the variable in the store.</em> |

*This class implements [\Polyfony\Store\StoreInterface](#interface-polyfonystorestoreinterface)*

<hr />

### Class: \Polyfony\Store\Database

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>mixed</em> <strong>$variable</strong>)</strong> : <em>mixed</em> |
| public static | <strong>has(</strong><em>mixed</em> <strong>$variable</strong>)</strong> : <em>bool</em> |
| public static | <strong>put(</strong><em>mixed</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value=null</strong>, <em>bool</em> <strong>$overwrite=false</strong>)</strong> : <em>void</em> |
| public static | <strong>remove(</strong><em>mixed</em> <strong>$variable</strong>)</strong> : <em>void</em> |

*This class implements [\Polyfony\Store\StoreInterface](#interface-polyfonystorestoreinterface)*

<hr />

### Class: \Polyfony\Store\Memcache

| Visibility | Function |
|:-----------|:---------|
| public static | <strong>get(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>mixed</em><br /><em>Return the variable's value from the store.</em> |
| public static | <strong>has(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable exists or not.</em><br /><em>Check whether the variable exists in the store.</em> |
| public static | <strong>put(</strong><em>string</em> <strong>$variable</strong>, <em>mixed</em> <strong>$value</strong>, <em>bool/boolean</em> <strong>$overwrite=false</strong>)</strong> : <em>boolean If we managed to store the variable.</em><br /><em>Store a variable for use.</em> |
| public static | <strong>remove(</strong><em>string</em> <strong>$variable</strong>)</strong> : <em>boolean If the variable was removed successfully.</em><br /><em>Remove the variable in the store.</em> |
| public static | <strong>setup(</strong><em>string</em> <strong>$server</strong>, <em>string</em> <strong>$host</strong>, <em>string</em> <strong>$port</strong>)</strong> : <em>void</em><br /><em>Setup Memcache for storing data.</em> |

*This class implements [\Polyfony\Store\StoreInterface](#interface-polyfonystorestoreinterface)*
