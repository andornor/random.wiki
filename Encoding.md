Convert base64 encoded lines (like from email) to a binary file for analysis.

    #!/bin/python
    import base64
    import sys
    
    base64_string = ""
    for line in sys.stdin:
        base64_string += line
    
    print base64.b64decode(base64_string)
