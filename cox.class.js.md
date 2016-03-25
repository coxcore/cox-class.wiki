# COXCORE Class Library

>객체 생성, 상속 등의 기능을 Class 처럼 할 수 있도록 구현해주고, 객체를 관리할 때 유용한 Util 함수를 확장기능으로 제공한다. 

## cox.createClass

#### Class 생성

`cox.createClass` 메서드에 `prototype`으로 사용할 객체를 전달하여 Class를 생성한다.

```javascript

// Class 생성
var CustomClass = cox.createClass({
	// Prototype으로 사용할 객체
});

```


#### 생성자 함수 정의

생성자 함수는 `constructor` 속성으로 정의할 수 있다. 생성자 함수의 이름을 설정하면 상속구조 파악에 도움이 된다.

```javascript

var CustomClass = cox.createClass({

	// 생성자 함수 정의
	constructor: function CustomClass() {
		// code..
	}

});

```


#### Property 및 Method 정의

```javascript

var CustomClass = cox.createClass({

	constructor: function CustomClass() {
	},

	// property 정의
	exampleProperty: 'value',

	// method 정의
	exampleMethod: function() {
	}

});

```

#### Static Property 및 Method 정의

`__static` 속성에서 static 요소들을 object로 참조한다.

```javascript

var CustomClass = cox.createClass({

	// static 속성 정의
	__static: {

		staticProperty: 'value',

		staticMethod: function() {
		}

	},

	constructor: function CustomClass() {
	}

});

```

Static 속성은 다음과 같이 사용할 수 있다.

```javascript

console.log( CustomClass.staticProperty );

CustomClass.staticMethod();

```

## Extends Class

#### 상속

`__extends` 속성으로 상속할 Class를 참조한다.

```javascript

var SuperClass = cox.createClass({

	constructor: function SuperClass() {
	}

});

var SubClass = cox.createClass({

	// Class 상속
	__extends: SuperClass,

	constructor: function SubClass() {
	}

});

```

여러단계의 상속도 정상적으로 처리된다.

```javascript

var A = cox.createClass({

	constructor: function A() {
		this.a = 'a';
		this.val = 'aaa';
	},

	pa: 'pa'

});

// A를 상속
var B = cox.createClass({

	__extends: A,

	constructor: function B() {
		this.b = 'b';
		this.val = 'bbb';
	},

	pb: 'pb'

});

// A를 상속한 B를 상속
var C = cox.createClass({

	__extends: B,

	constructor: function C() {
		this.c = 'c';
		this.val = 'ccc';
	},

	pc: 'pc'

});

var insC = new C();

console.log(insC.a); // 'a';
console.log(insC.b); // 'b';
console.log(insC.c); // 'c';
console.log(insC.pa); // 'pa';
console.log(insC.pb); // 'pb';
console.log(insC.pc); // 'pc';
console.log(insC.val); // 'ccc';

```


#### Sub Class에서 Super Class의 생성자 함수 호출

기본적으로는 Sub Class의 생성자 함수가 호출되기 전에 Super Class의 생성자 함수가 자동으로 호출되지만, 임의로 Super Class의 생성자 함수를 호출하려면 Sub Class의 생성자 함수에서 `this.__super()` 형태로 한번만 호출한다.

```javascript

var SuperClass = cox.createClass({

	constructor: function SuperClass(param) {
	}

});

var SubClass = cox.createClass({

	__extends: SuperClass,

	constructor: function SubClass(param) {

		// Super Class 생성자 호출
		this.__super(param + ' modifyed');

	}

});

```


#### Override Method

Method를 override 한 경우 Sub Class에서 Super Class의 method는 해당 메서드에서 `this.__origin('SuperClassMethod')` 형태로 호출할 수 있다. 

```javascript

var SuperClass = cox.createClass({

	constructor: function SuperClass(param) {
	},

	testMethod: function() {
	}

});

var SubClass = cox.createClass({

	__extends: SuperClass,

	constructor: function SubClass() {
	},

	testMethod: function() {

		// Super Class Method 호출
		this.__origin('testMethod');

	}

});

```


#### Prototype Chain 사용 선택

`cox.class`의 기본값은 prototype chain 을 사용하지 않는다.
하지만 Class를 상속할 때 prototype chain 사용 여부를 사용자가 선택할 수 있다.

`cox.class.js` 파일에서 아래 부분을 찾아 조건문의 조건을 `true/false`로 설정한다.

```javascript

// 상속에 prototype chain을 사용하려면 true, 그렇지 않으면 false
if (false) {

```


## Example

```javascript

// Class 정의
var CustomClass = cox.createClass({

    // 상속할 클래스 <- Optional
    __extends: SuperClass,

    // Static 속성 <- Optional
    __static: {
        // 내부 사용시 : this.__static.STATIC_PROP
        STATIC_PROP: null
    },

    // 생성자
    // 생성자 함수 이름 설정을 권장함 <- Optional
    constructor: function ClassName(param) {
        // Super 클래스 생성자 호출 <- Optional
        this.__super(param);
    },

    // [convention] 비공개 속성 (상속한 Class에서는 접근 가능함)
    _privateProp: null,

    // [convention] 비공개 메서드 (상속한 Class에서는 접근 가능함)
    _privateMethod: function() {
    },

    // 속성
    publicProp: null,

    // 메서드
    publicMethod: function() {
    },

    // override 메서드
    overrideMethod: function(param) {
        // Super 클래스 메서드 호출 <- Optional
        this.__origin('overrideMethod', param);
     }

});


// 객체 생성
var instance = new CustomClass();

```



## 그 외 Method


#### cox.each

배열을 순회하며 Callback 함수를 호출한다. 

```javascript

var arr = ['a', 'b', 'c'];
var callback = function(value, index, param) {
	console.log(value, index, param);
}; 

cox.each(arr, callback, 'extra parameter');

// a, 0, 'extra parameter'
// b, 1, 'extra parameter'
// c, 2, 'extra parameter'

```

`return` 값이 있는 경우는 해당 값을 반환하고 순회를 중단한다.
 
```javascript

var arr = ['a', 'b', 'c'];
var search = function(value, index, param) {
	if (value === param) {
		return index;
	}
}; 

console.log( cox.each(arr, search, 'b') ); // 1

```


#### cox.isArray

`Array.isArray`를 사용할 수 없는 경우는 `typeof`가 `array`인지를 체크한다.

```javascript

var obj1 = {};
var obj2 = [];

console.log( cox.isArray(obj1) ); // false
console.log( cox.isArray(obj2) ); // true

```


#### cox.isFunction

`typeof`가 `function`인지를 체크한다.

```javascript

var fnc1 = {};
var fnc2 = function() {};

console.log( cox.isFunction(fnc1) ); // false
console.log( cox.isFunction(fnc2) ); // true

```


#### cox.isString

`typeof`가 `string`인지를 체크한다.

```javascript

var str1 = 'test';
var str2 = {};

console.log( cox.isString(str1) ); // true
console.log( cox.isString(str2) ); // false

```


#### cox.isNull

`typeof`가 `null` 혹은 `undefined` 인지를 체크한다.

```javascript

var val1 = '';
var val2 = false;
var val3 = null;
var val4;

console.log( cox.isNull(val1) ); // false
console.log( cox.isNull(val2) ); // false
console.log( cox.isNull(val3) ); // true
console.log( cox.isNull(val4) ); // true

```


#### cox.isObject

`typeof`가 `object` 인지를 체크하지만, `null`, `Array`는 `false` 처리된다. 

```javascript

var val1 = {};
var val2 = [];
var val3 = null;

console.log( cox.isObject(val1) ); // true
console.log( cox.isObject(val2) ); // false
console.log( cox.isObject(val3) ); // false

```


#### cox.proxy

`Function.prototype.bind`를 사용할 수 없는 경우, `apply`로 동일한 기능을 구현한 함수를 반환한다.

```javascript

var obj = {};

var fnc = function() {
	console.log(this === obj);
};

var proxyFnc = cox.proxy(obj, fnc);

fnc(); // false
proxyFnc(); // true

```


#### cox.createObject

`Object.create`를 사용할 수 없는 경우는 동일한 기능을 구현한 함수를 반환한다.

```javascript

var obj1 = {};
var obj2 = cox.createObject(obj1);

console.log(obj2.__proto__ === obj1);

```


#### cox.isInstance

Class 상속에서 prototype chain을 사용하지 않는 경우 `instanceof`를 대체한다.

```javascript

var ExtraClass = cox.createClass({

	constructor: function ExtraClass() {
	}

});

var SuperClass = cox.createClass({

	constructor: function SuperClass() {
	}

});

var SubClass = cox.createClass({

	__extends: SuperClass,

	constructor: function SubClass() {
	}

});

var instance = new SubClass();

console.log( cox.isInstance(instance, ExtraClass) ); // false
console.log( cox.isInstance(instance, SuperClass) ); // true
console.log( cox.isInstance(instance, SubClass) ); // true 

```


## Convention

- `private` 요소는 `_`를 붙여서 정의한다.
- 다른 Class를 상속하는 경우, 상속한 Class는 Super Class의 `private` 요소에 접근할 수 있다.(`protected`로 간주함)
- Class 구조는 최초 정의한 형태에서 동적으로 변경하지 않는다. (`prototype` 수정 등)