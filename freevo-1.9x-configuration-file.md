Once the fxd files are stored into a folder, you can automatically add them to freevo configuration by adding this code after the IMAGE_ITEMS definition.

This code checks the configured folder an adds its content to the image menu list.


    import os
    freevofxduserpath = os.path.join(os.getenv('HOME'),".freevo/fxd/Shotwellfilters/")
    for entry in os.listdir (freevofxduserpath):
    	IMAGE_ITEMS.append ( (os.path.splitext(entry)[0], os.path.join(freevofxduserpath,entry)) )


