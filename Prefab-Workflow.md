## Original CRS (Before Unity5)
For multi-developer development, Prefab dynamic instantiating was good before Unity5.  
> このようにプレハブへの分割を行うにしても、そのプレハブをシーンに配置しておけばいいじゃないか、と思われるかもしれません。残念ながら Unity 4 においては、これはあまり望ましい結果を導きません。Unity 4 はシーンファイルの中にプレハブの内容も含めてしまう設計になってしまっているためです。そのため、プレハブのみへの変更もシーンファイルへ波及してしまいます。  
> ちなみに、Unity 5 ではこの点は改善されていて、プレハブの内容はシーンファイル内に保存されないようになりました。この改善により、今回の CRS プロジェクトのような分かりにくい設計は不要になるはずです。  
> [CRS wiki](https://github.com/unity3d-jp/unitychan-crs/wiki)  

## Unity 5 ~
Build as Prefab, then simply place (instantiate) them on Scene.  