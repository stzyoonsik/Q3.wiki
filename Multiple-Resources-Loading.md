~~~
private function getResource():Array
{
	var directory:File = File.applicationDirectory.resolvePath("resources");
		
	var array:Array = directory.getDirectoryListing();			

	return array;
}	
~~~

bin-debug/resources 폴더의 모든 파일들을 가져와 각각을 array에 담고 푸쉬한다

~~~
private function countImageFile(resourceArray:Array):void
{			
	for(var i:int = 0; i<resourceArray.length; ++i)
	{				
		var url:String = resourceArray[i].url; 		
		url = url.substring(5, url.length);	
		
		_urlArray.push(url);					
		_fileCount++;
	}
}
~~~

array에 담긴 각각의 파일에 .url을 쓰면 String 타입으로 파일명을 받아올 수 있다.  
파일이름.확장자명 이 담긴 String을 urlArray에 푸쉬한다.


~~~
private function buildLoader():void
{
	for(var i:int = 0; i<_urlArray.length; ++i)
	{
		var loader:Loader = new Loader();				
		loader.load(new URLRequest(_urlArray[i]));
		loader.contentLoaderInfo.addEventListener(Event.COMPLETE, onLoaderComplete);				
		loader.contentLoaderInfo.addEventListener(IOErrorEvent.IO_ERROR, onLoaderFailed);
		
	}			
			
}			
~~~
urlArray에 담긴 파일명을 가진 파일을 로드하고, 이벤트 리스너에 등록한다.  
각각의 파일은 로딩이 성공했다면, onLoaderComplete를 호출하고, 실패했다면 onLoaderFailed를 호출한다.
Loader로 가져올수 있는 파일의 종류는 jpg, png, gif(not animation), swf등이 있다.  
그렇기 때문에 따로 확장자가 bmp인지, txt인지 등의 검사는 할 필요가 없다. (로딩 실패)