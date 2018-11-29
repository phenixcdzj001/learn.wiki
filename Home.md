import sys; 
if not "/home/a/" in sys.path:
    sys.path.append("/home/a/") 
if not 'b' in sys.modules:
    b = __import__('b')
else:
    exec('import b')
    b = exec('reload(b)')

Verilog、System Verilog及System c，uvm