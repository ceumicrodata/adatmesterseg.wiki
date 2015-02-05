
Miért Python?
-------------
## Things I love about Python
### Human readable keywords and syntax
    if bkv not in firms:
    firms.append(bkv)
### No boilerplate
    int main()
    	{
         		int i;
         		for (i = 0; i < 10; i++)
         		{
              		printf ("Hello\n");
             		printf ("World\n");
         		}
         	return 0;
    	}
versus
    def main():
        for i in range(10):
            print 'Hello\n'
            print 'World\n'
        return 0
### Flexible use of variables
    list = [4,'text',matrix([0,1])]
    for item in list:
        print item*2
results in 
    8
    texttext
    [[0 2]]
### Everything is an object
    "FILENAME".lower()
rather than
    lower("FILENAME")
