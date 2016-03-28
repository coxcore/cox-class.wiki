# COXCORE Module Builder
>사용한 Class와 Module만 골라서 의존성에 맞게 병합하여 새로운 파일로 만들어주는 Node Module

## build.js

#### 실행

저장소 `root` 경로에 있는 `build.js` 에서 옵션을 설정한 후 해당 Module을 node에서 실행한다.

`build.js` 파일은 `cox.node.builder.js` Node Module을 사용하여 App Module을 병합한다.

```javascript
$ node build
```

#### Options

공통으로 적용되는 옵션은 `config` 메서드를 이용하고, 개별적으로 적용하는 옵션은 `build` 메서드에 따로 전달한다.

설정할 수 있는 옵션은 두 메서드 모두 동일하다.

- `libBanner` : Module을 병합한 js 파일의 Banner 주석
- `libHead` : 병합한 코드의 상단에 들어갈 내용
- `libSeparator` : Module과 Module 사이에 들어갈 내용
- `libFoot` : 병합한 코드의 하단에 들어갈 내용
- `libRoot` : Library의 Root 경로, 이 경로를 기준으로 Module을 탐색한다.
- `src` : 사용된 Module을 탐색할 Index 파일, 이 파일을 기준으로 사용된 Module의 의존관계를 탐색한다.
- `dest` : 병합한 소스를 저장할 파일
- `devCwd` : Library를 사용하는 `Html` 파일의 경로
- `devRoot` : `devCwd` 기준으로 병합하기 전 Module을 참조할 Root 경로
- `devDest` : 병합하기 전 Module을 include하는 임시 js 파일 

```javascript

(function() {

    var builder = require('./src/js/node/cox.node.builder');

    builder.config({
        //libBanner: '/*!  APP MODULES  */',
        //libHead: '(function() {\n',
        //libSeparator: '\n\n',
        //libFoot: '\n})();\n',

        //libRoot: 'src/js/lib/',
        //src: 'src/js/lib/app/index.js',
        //dest: 'src/js/app.js',

        //devCwd: 'src/',
        //devRoot: './',
        //devDest: 'src/js/app.dev.js'
    });

    builder.build({
        //libBanner: '/*!  APP MODULES  */',
        //libHead: '(function() {\n',
        //libSeparator: '\n\n',
        //libFoot: '\n})();\n',

        //libRoot: 'src/js/lib/',
        //src: 'src/js/lib/app/index.js',
        //dest: 'src/js/app.js',

        //devCwd: 'src/',
        //devRoot: './',
        //devDest: 'src/js/app.dev.js'
    });
    

})();

``` 

#### Build

`build`는 여러번 처리할 수 있다.

```javascript

(function() {

    var builder = require('./src/js/node/cox.node.builder');

	builder.build({
        libBanner: '/*!  APP Common  */',
        src: 'src/js/lib/app/common.js',
        dest: 'src/js/app.common.js',
        devDest: 'src/js/app.common.dev.js'
    });

    builder.build({
        libBanner: '/*!  APP Page #1  */',
        src: 'src/js/lib/app/page1.js',
        dest: 'src/js/app.page1.js',
        devDest: 'src/js/app.page1.dev.js'
    });

	builder.build({
        libBanner: '/*!  APP Page #2  */',
        src: 'src/js/lib/app/page2.js',
        dest: 'src/js/app.page2.js',
        devDest: 'src/js/app.page2.dev.js'
    });
    
})();

``` 

`src`는 여러개의 파일을 설정할 수 있다.

```javascript

(function() {

    var builder = require('./src/js/node/cox.node.builder');

	builder.build({
        src: [
			'src/js/lib/mylib/utils.js',
			'src/js/lib/app/utils.js',
			'src/js/lib/app/common.js'
		]
    });
    
})();

```


`devDest` 값을 비우면 개발용 임시 js 파일을 생성하지 않는다.

```javascript

(function() {

    var builder = require('./src/js/node/cox.node.builder');

	builder.build({
        devDest: null
    });
    
})();

```

## 개발용 임시 JS 파일

개발용 임시 JS 파일을 사용하면, Module js 파일을 `document.write`로 처리해서 병합되지 않은 상태로 사용하기 때문에 내용 수정후 매번 Build 하지 않아도 된다.

단, 파일이 추가되거나 삭제되는 경우는 임시 JS 파일을 갱신하기 위해 Build를 해야 한다.


#### 개발용 임시 JS 예시

```javascript
document.write('<script src="./js/lib/cox.module.js"></script>');
document.write('<script src="./js/lib/cox.class.js"></script>');
document.write('<script src="./js/lib/cox/events.EventDispatcher.js"></script>');
document.write('<script src="./js/lib/cox/controls.Adapter.js"></script>');
document.write('<script src="./js/lib/app/sample.CustomClass.js"></script>');
document.write('<script src="./js/lib/app/index.js"></script>');
```

## Task Runner에 적용


#### Grunt

준비중


#### Gulp

준비중


## License

MIT License