Welcome to the Python3.5.2 wiki!

Everbody is good! i am a friend to solve the connection ODPS about Python version 3.5.2.
About the bug mentioned in Python version 3.5.2 Erro:TypeError: descriptor '__subclasses__' of 'type' object needs an argument,the erro to see https://github.com/tmbo/questionary/pull/17.

However ,here I am modifying the method in the source code to operate ODPS.


First, modify the abc.py file, comment out the "Check if it’s a subclass of subclass(recursive)" to "return True"
The second,modify the modles.py file,modify "for k ,vs in to_key_val_list(data):" to "for k ,vs in to_key_val_list(data.items()):" in the "_encode_params_" methods;