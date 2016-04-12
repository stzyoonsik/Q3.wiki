~~~
public function createButton(text:String, x:int, y:int, bgcolor:uint):SimpleButton
{			
	var name:TextField = new TextField();
	name.text = text;
	name.autoSize = "left";
	name.border = true;
	name.background = true;
	name.backgroundColor = bgcolor;
			
	var button:SimpleButton = new SimpleButton();
	button.upState = name;			
	button.overState = name;
	button.hitTestState = name;
	button.x = x;
	button.y = y;
	addChild(button);
		
	return button;
}
~~~

+ 말 그대로 심플하게 버튼을 만들수 있게 해주는 클래스이다.  
+ 버튼 안에 넣을 글자를 TextField를 통해 생성한 뒤, button에 입히는 방식이다. 
+ upState는 평소상태, overState는 마우스 hover 상태, hitTestState는 clickable 상태 이다.