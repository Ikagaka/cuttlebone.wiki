# cuttlebone.Named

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

