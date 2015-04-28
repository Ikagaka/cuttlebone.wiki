# how to use
```bash
mkdir helloworld
cd helloworld
npm install -g bower
bower install cuttlebone
bower install Narazaka/surfaces_txt2yaml
bower install narloader#fc0f19a3e854c31c81aa5b7141b509d7d9165134
bower install lodash
bower install zepto
touch index.html
```

write `index.html` like this

```html
<script src="bower_components/bluebird/js/browser/bluebird.min.js"></script>
<script src="bower_components/encoding-japanese/encoding.js"></script>
<script src="bower_components/jszip/dist/jszip.min.js"></script>
<script src="bower_components/narloader/NarLoader.js"></script>
<script src="bower_components/surfaces_txt2yaml/lib/surfaces_txt2yaml.js"></script>
<script src="bower_components/lodash/lodash.min.js"></script>
<script src="bower_components/zepto/zepto.min.js"></script>
<script src="bower_components/cuttlebone/release/cuttlebone.js"></script>
<script>
$(function(){
  var nmdmgr = new cuttlebone.Shell.NamedManager();
  $(nmdmgr.element).appendTo("body");
  
  Promise.all([
    new Promise(function(resolve, reject){
      NarLoader.loadFromURL("bower_components/cuttlebone/nar/origin.nar").then(function(nanikaDir) {
        resolve(nanikaDir.asArrayBuffer());
      });
    }),
    new Promise(function(resolve, reject){
      NarLoader.loadFromURL("../bower_components/cuttlebone/nar/mobilemaster.nar").then(function(nanikaDir) {
        resolve(nanikaDir.getDirectory("shell/master").asArrayBuffer());
      });
    })
  ]).then(function(tmp){
    var balloonDir = tmp[0];
    var shellDir = tmp[1];
    var shell = new cuttlebone.Shell.Shell(shellDir);
    var balloon = new cuttlebone.Shell.Balloon(balloonDir);
    return Promise.all([shell.load(), balloon.load()]);
  }).then(function(tmp) {
    var balloon = tmp[0];
    var shell = tmp[1];
    var hwnd = nmdmgr.materialize(shell, balloon);
    var named = nmdmgr.named(hwnd);
    return named.load();
  }).then(function(named){
    named.scope(0).surface(0).talk("Hello,world!");
  }).catch(console.error.bind(console));
});
</script>
```

# how to build

```bash
git clone https://github.com/Ikagaka/cuttlebone.git
cd cuttlebone
npm run init
```

and open localhost:8888/test/