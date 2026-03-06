import inspect

def analyser(func):
    print(f"analyzing: {func.__name__}")
    
    signature = inspect.signature(func)
    
    for name, param in signature.parameters.items():
        if param.kind == param.POSITIONAL_OR_KEYWORD:
            if param.annotation != param.empty:
                type_name = param.annotation.__name__
            else:
                type_name = "type not set"
            
            print(f"name: {name}, type: {type_name}")

def myFunction(oid: int):
    pass

analyser(myFunction)
