# NamedManager,Named,Scope
これらはドラッグ＆ドロップやスコープ間の重なりも管理するためのクラスです。いわゆるウィンドウマネージャです。

## Usage

```js
var nmgr = new cuttlebone.NamedManager();
var nid = nmgr.materialize(shell, balloon);
var named = nmgr.named(nid);
named.scope(0);
named.scope().surface(0);
named.scope(1);
named.scope().surface(10);
named.scope(0);
named.scope().blimp(0)
named.scope().blimp().talk("H");
named.scope().blimp().talk("e");
named.scope().blimp().talk("l");
named.scope().blimp().talk("l");
named.scope().blimp().talk("o");
named.scope().blimp().talk(" ");
named.scope().blimp().anchorBegin("WorldAnchor");
named.scope().blimp().talk("W");
named.scope().blimp().talk("o");
named.scope().blimp().talk("r");
named.scope().blimp().talk("l");
named.scope().blimp().talk("d");
named.scope().blimp().anchorEnd();
named.scope().blimp().talk("!");
named.scope().blimp().br();
named.scope(1);
...
```

この例はwaitを管理をしていないので一瞬で表示されます。

# NamedManager
## new NamedManager(): NamedManagerObject

### NamedManagerObject.element
```jade
div.namedMgr
  div.named
    div.scope
      style(scoped)
      div.surface
        canvas.surfaceCanvas
      div.blimp
        canvas.blimpCanvas
        div.blimpText
    div.scope
    ...
  div.named
  ...
```

## NamedManager#destructor(): void

## NamedManager#materialize(shell:Shell, balloon:Balloon): number

## NamedManager#named(namedId: number): Named

## NamedManager#vanish(namedId: number): void


# Named
## new Named#(shell: ShellObject, balloon: BalloonObject): NamedObject

コンストラクタです。ゴーストの起動に必要なDOMを構築します。

```js
Promise.all([
  new Promise(function(resolve, reject){
    var loader = new Nar.Load();
    loader.loadFromURL("./mobilemaster.nar", function(err, nar){
      if(!!err) return reject(err);
      var shell = new Shell(nar.getDirectory(/shell\/master\//));
      shell.load(function(err){
        if(!!err) return reject(err);
        resolve(shell);
      });
    });
  }),
  new Promise(function(resolve, reject){
    var loader = new Nar.Load();
    loader.loadFromURL("./node_modules/ikagaka.balloon.js/vender/origin.nar", function(err){
      if(!!err) return reject(err);
      var balloon = new Balloon(nar.directory);
      balloon.load(function(err){
        if(!!err) return reject(err);
        resolve(balloon);
      });
    });
  })
]).then(function(tmp){
  var shell = tmp[0];
  var balloon = tmp[1];
  var nmgr = new NamedManager();
  var nid = nmgr.materialize(shell, balloon);
  var named = nmgr.named(nid);

  $(named.element).appendTo("body")
}).catch(function(err){ console.error(err.stack) });
```


### NamedObject.element: HTMLElement

div.namedへの参照です。

```jade
div.named
  div.scope
    style(scoped)
    div.surface
      canvas.surfaceCanvas
    div.blimp
      canvas.blimpCanvas
      div.blimpText
  div.scope
  ...
```

## Named#load(): Promise\<Named\>

DOMにNamedDOMをインサートします。

## Named#scope( scopeId: number? ): ScopeObject

ScopeのDOM要素を確保します。

### ScopeObject.surface( surfaceId: string? ): SurfaceObject
\\s[n]

### ScopeObject.blimp( blimpId: number? ): BlimpObject
\\b[n]

#### BlimpObject.talk( char: string ): void
バルーンに文字を追加します。

#### BlimpObject.br( ratio: number? ): void
\\n
\\n\[half] (ratio = 0.5)
\\n[]

#### BlimpObject.clear(): void
\\c

#### BlimpObject.choice( label: string, choiceId: string, args: string... ): void
\\q[label, choiceId]
\\q[label, choiceId, ...]

#### BlimpObject.choiceBegin( choiceId: string, args: string... ): void
\\__q[choiceId]
\\__q[choiceId,...]

#### BlimpObject.choiceEnd(): void
\\__q

#### BlimpObject.anchorBegin( anchorId: string, args: string... ): void
\\_a[anchorId]
\\_a[anchorId,...]

#### BlimpObject.anchorEnd(): void
\\_a

#### BlimpObject.marker(): void
\\!\[*]

#### BlimpObject.showWait(): void
\\x用マーカーを表示

#### BlimpObject.location( x: number?, y: number? ): void
\\_l[x,y]

## Named#openInputBox( InputId: string, placeholder: string ): void
\\![open,inputbox,InputId,wait,placeholder]

## Named#openCommunicateBox(): void
\\![open,communicatebox]

## Named#on(eventType:string, eventObject:Object): void
|  eventType | eventObject |
|:----------:|:-----------:|
| mousedown  |button: number,<br> offsetX: number,<br> offsetY: number,<br> region: string,<br> scope: number,<br> type: string,<br> wheel: number
| mousemove  |button: number,<br> offsetX: number,<br> offsetY: number,<br> region: string,<br> scope: number,<br> type: string,<br> wheel: number
| mouseup    |button: number,<br> offsetX: number,<br> offsetY: number,<br> region: string,<br> scope: number,<br> type: string,<br> wheel: number
| mouseclick |button: number,<br> offsetX: number,<br> offsetY: number,<br> region: string,<br> scope: number,<br> type: string,<br> wheel: number
| mousedblclick |button: number,<br> offsetX: number,<br> offsetY: number,<br> region: string,<br> scope: number,<br> type: string,<br> wheel: number
| balloonclick |type: string
| balloondblclick |type: string
| anchorselect |type: string,<br> id: string,<br> text: string,<br> args:string[]
| choiceselect |type: string,<br> id: string,<br> text: string,<br> args:string[]
| userinput    |type: string,<br> id: string,<br> content:string\|null
| communicateinput |type: string,<br> sender: string,<br> content:string\|null