关于JSGetObjectOps，详情原网址：https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/JSAPI_reference/JSGetObjectOps

JSObjectOps作为JS_NewObject的内部构件用来发现高级别的操作集，用于新建对象提供的类。所有的本地对象都有一个JSClass，它在对象槽中存储为一个私有指针。相反，所有的本地对象和宿主对象都有一个JSObjecMap（obj->map)，它在一些对象之间进行分享，里面包含有JSObjectOps *ops指针，用来分配对象操作的API请求。

JsObjectOps.defaultValue


typedef JSBool (*JSConvertOp)(JSContext *cx, JSObject *obj, JSType type,
    jsval *vp);
Name	Type	Description
cx	JSContext *	Pointer to the JS context in which the conversion is needed.
obj	JSObject *	The object to be converted.
type	JSType	The target type.
vp	jsval *	Out parameter. On success, the callback must store the converted value here.
