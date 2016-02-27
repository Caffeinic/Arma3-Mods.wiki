より複雑な処理

## OOP
もちろんSQFにそんなものはない. 
[Object Oriented scripting shell](https://community.bistudio.com/wiki/Object_Oriented_scripting_shell) なるものがあるが,
`CfgOO` を編集しないとクラスの宣言ができないなどの点で無理がある.

極力シンプルな実装を行う. マクロは使用しない. 

```
#define CLASS_INDEX_META 0
#define CLASS_INDEX_BASES 1
#define CLASS_INDEX_INIT 2
#define CLASS_INDEX_METHODS 3

#define OBJECT_INDEX_CLASS 0
#define OBJECT_INDEX_PROPERTIES 1

// クラスを作成する
class_make = {
	private ["_classID", "_meta", "_class", 
		"_baseClasses", "_init", "_methods"];
	
	_classID = 0;
	_meta = [_classID];
	_baseClasses = if (isNil "_this") then { [] } else { +_this };
	_methods = [];
	_init = { };
	_class = [_meta, _baseClasses, _init, _methods];
	_class;
};

// コンストラクタを登録
register_initializer = {
	params ["_class", "_init"];
	_class set [CLASS_INDEX_INIT, _init];
};

// メソッドを登録
register_method = {
	params ["_class", "_name", "_block"];
	[_class select CLASS_INDEX_METHODS, _name, _block] call BIS_fnc_setToPairs;
};

// インスタンスを作成 (new)
instantiate = {
	params ["_class"];
	private ["_arguments", "_object", "_init",
		"_properties"];
	_arguments = _this select [1, 100];
	_init = _class select CLASS_INDEX_INIT;
	_properties = [];
	_object = [_class, _properties];
	
	([_object] + _arguments) call _init;
	_object;
};

// オブジェクトのプロパティーを取得
property_get = {
	params ["_object", "_key", "_default"];
	private ["_properties", "_value"];
	_properties = _object select OBJECT_INDEX_PROPERTIES;
	_value = [_properties, _key, _default] call BIS_fnc_getFromPairs; 
	_value;
};

// オブジェクトのプロパティーを設定
property_set = {
	params ["_object", "_key", "_value"];
	private ["_properties"];
	_properties = _object select OBJECT_INDEX_PROPERTIES;
	[_properties, _key, _value] call BIS_fnc_setToPairs;
};

// メソッドを呼び出す
dynamic_invoke = {
	params ["_object", "_name"];
	private ["_arguments", "_class", "_class_traverse"];
	_arguments = _this select [2, 100];
	
	_class_traverse = {
		private ["_methods", "_method", "_result"];
		_methods = _this select CLASS_INDEX_METHODS;
		_method = [_methods, _name] call BIS_fnc_getFromPairs;
		if (!isNil "_method") exitWith {
			([_object] + _arguments) call _method;
		};
		
		{ 
			_result = _x call _class_traverse; 
			if (!isNil "_result") exitWith { _result };
		} forEach (_this select CLASS_INDEX_BASES);
	};
	
	_class = _object select OBJECT_INDEX_CLASS;
	_class call _class_traverse;
};


#undef CLASS_INDEX_META
#undef CLASS_INDEX_BASES
#undef CLASS_INDEX_INIT
#undef CLASS_INDEX_METHODS
#undef OBJECT_INDEX_CLASS
#undef OBJECT_INDEX_PROPERTIES
```

使用例
```
// 基底クラス "動物"
Animal = call class_make;

// コンストラクタ
Animal_init = {
	params ["_self"];
	[_self, "cry", "..."] call property_set;
};
[Animal, Animal_init] call register_initializer;

// 動物が"鳴く"メソッド
Animal_cry = {
	params ["_self"];
	_cry = [_self, "cry"] call property_get;
	systemChat (format ["%1!", _cry]);
};
[Animal, "cry", Animal_cry] call register_method;

// 具体クラス "犬"
Dog = [Animal] call class_make;
[Dog, {
	params ["_self"];
	[_self, "cry", "Bark"] call property_set; // 鳴き声を設定
}] call register_initializer;

// 具体クラス "猫"
Cat = [Animal] call class_make;
[Cat, {
	params ["_self"];
	[_self, "cry", "Meow"] call property_set;
}] call register_initializer;

// 具体クラス "鳥"
Bird = [Animal] call class_make;
[Bird, {
	params ["_self"];
	[_self, "cry", "Chirp"] call property_set;
}] call register_initializer;

// オーバライド
Bird_cry = {
	params ["_self"];
	_cry = [_self, "cry"] call property_get;
	systemChat (format ["%1! %1! %1!", _cry]);
};
[Bird, "cry", Bird_cry] call register_method;

// 鴨. 鳥を継承
Duck = [Bird] call class_make;
[Duck, {
	params ["_self"];
	[_self, "cry", "Quack"] call property_set;
}] call register_initializer;

// それぞれのクラスをインスタンス化
_animals = [Dog, Cat, Duck] apply { [_x] call instantiate };
// 動物を鳴かせてみる
{ [_x, "cry"] call dynamic_invoke; } forEach _animals;

// Bark!
// Meow!
// Quack! Quack! Quack!
```