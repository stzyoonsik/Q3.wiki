~~~
private function getResource():Array
{
	var directory:File = File.applicationDirectory;
	var array:Array = directory.getDirectoryListing();			
			
	return array;
}	
~~~

bin-debug 폴더의 모든 파일들을 가져와 각각을 array에 담고 푸쉬한다

~~~
private function findOnlyImageFile(resourceArray:Array):void
{			
	for(var i:int = 0; i<resourceArray.length; ++i)
	{				
				
		var url:String = resourceArray[i].url; 
				
		var extension:String = url.substr(url.lastIndexOf(".") + 1, url.length);
				
		if(extension == "png" || extension == "jpg")
		{
			url = url.substring(5, url.length);	
			_urlArray.push(url);					
					
		}
	}
}
~~~

array에 담긴 각각의 파일에 .url을 쓰면 String 타입으로 파일명을 받아올 수 있다.  
파일이름의 마지막 "." (확장자)를 기준으로 확장자 명을 가져와서 png 또는 jpg일 경우에만  
파일이름.확장자명 이 담긴 String을 urlArray에 푸쉬한다.


~~~
private function buildLoader():void
{
	for(var i:int = 0; i<_urlArray.length; ++i)
	{
		var loader:Loader = new Loader();
		
		loader.load(new URLRequest(_urlArray[i]));
		loader.contentLoaderInfo.addEventListener(Event.COMPLETE, onLoaderComplete);				
		
	}			
	
}		
~~~
urlArray에 담긴 파일명을 가진 파일을 로드하고, 이벤트 리스너에 등록한다.