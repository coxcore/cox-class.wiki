# COXCORE Module Manager

>Class와 Module을 관리하고 의존성 처리를 해주는 확장 기능을 추가한다.


## cox.define

#### Module 생성 함수 정의

`cox.define`에 Module 이름과 Module을 생성하는 함수를 파라미터로 전달한다.

```javascript

// Module 생성 함수 정의 - 파라미터 ns는 cox 참조
cox.define('path.moduleName', function(ns) {

	// private

	return {
		// public
	};

});

```


#### 즉시 실행 함수 처리

`cox.define`에 함수만 전달하면, 즉시 실행 함수로 처리한다.

```javascript

// 파라미터 ns는 cox 참조
cox.define(function(ns) {

	// 처리코드

});

```

큰 의미는 없지만, 아래 코드를 대체할 수 있다.

```javascript

(function(ns) {

	// 처리코드

})(cox);

```


## cox.defineModule

#### Module 정의

`cox.defineModule`에 Module 이름과 Module을 파라미터로 전달한다.
`cox.define`과의 차이점은 Module 생성 함수가 아닌 Module을 직접 전달한다.

```javascript

// Module 정의
cox.defineModule('path.moduleName', {

		// public

});

```


## cox.module

#### Module 사용

정의한 Module은 `cox.module`를 사용하여 반환한다.
최초 반환 시점에 Module 생성 함수를 실행하여 Module을 생성하고, 이후에는 생성된 Module을 재사용한다.

```javascript

// Module 참조를 반환
var moduleName = cox.module('path.moduleName');

```


#### Module 의존성 처리 

Module은 선언 순서와 상관 없이 참조할 수 있다.

```javascript

cox.define('path.customModule', function(ns) {

	// 의존모듈
	var testModule = cox.module('path.testModule');

	return {
		printName: function() {
			console.log( testModule.getName() );
		}
	};

});

cox.define('path.testModule', function(ns) {

	return {
		getName: fucntion() {
			return 'testModule';
		}
	};

});


var customModule = cox.module('path.customModule');
customModule.printName(); // 'testModule'  

```


## Class 선언

#### cox.define으로 Class 선언

`cox.define`으로 설정하는 Module이 `constructor` 속성을 가지고 있으면 Class로 처리된다. 

```javascript

cox.define('path.ClassName', function(ns) {

	// Module에 constructor 속성이 있으면 Class로 처리된다.
	return {

		constructor: function ClassName() {
		}

	};

});

```



#### cox.module로 Class 사용

```javascript

var ClassName = cox.module('path.ClassName');

var instance = new ClassName();

```


## Module 순환 참조 금지

Module간의 의존성은 한쪽으로만 가능하다.

```javascript

cox.define('path.customModule', function(ns) {

	// 의존모듈
	var testModule = cox.module('path.testModule');

	return {};

});

cox.define('path.testModule', function(ns) {

	// 의존모듈
	var customModule = cox.module('path.customModule');

	return {};

});


var customModule = cox.module('path.customModule'); // 순환참조 오류로 처리됨

```

순환 참조가 필요한 경우는 Module을 사용하는 시점에 method 등의 파라미터로 전달받도록 한다.

```javascript

cox.define('path.customModule', function(ns) {

	// 의존모듈
	var testModule;

	return {
		init: function(module) {
			testModule = module;
		}
	};

});

cox.define('path.testModule', function(ns) {

	// 의존모듈
	var customModule = cox.module('path.customModule');

	return {};

});

// testModule은 customModule에 의존
var testModule = cox.module('path.testModule');
var customModule = cox.module('path.customModule');

// customModule은 testModule을 module 선언 후에 참조한다.
customModule.init(testModule);

```


## Library 파일 관리

Module의 의존성은 관리해주는 것이 Module별로 분리하여 제작된 js 파일을 알아서 로드 해준다는 의미는 아니지만, 파일을 로드할 때 순서를 관리하지 않아도 된다.



## Convention

- Module은 서로 참조하지 않는다.(Module 순환 참조 금지 내용을 참고)
- 의존 Module은 가급적이면 Module 상단에 선언한다.
- Module의 변수명은 path를 제외한 Module명과 동일하게 한다. 


## License

MIT License