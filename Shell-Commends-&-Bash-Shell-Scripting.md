Implement ALU function with bash script. Then call it from shell commands line and test the return.

A word is implemented as a string of 0 & 1. This script can accepts one, two, or three arguments. Then different action will be taken.

```bash
word() {
	# dispatch message to word function
	case $# in
	0)  # show usage message if no arguments
	    usage
	    return 0
	    ;;
	1)  # echo word if one argument
	    echo $(parseWord $1)
	    return 0
	    ;;
	2)  # get specified bit of word
	    echo $(getBitOfWord $(parseWord $1) $2)
	    exit 0
	    ;;
	3)  # set specified bit of word to bit
	    echo $(setBitOfWord $(parseWord $1) $2 $3)
	    exit 0
	    ;;
	*)  # show usage message if too many arguments
	    usage
	    exit 1
	esac
}
```

The scripting can be called from command line. Parameters are operation/function, the type of argument required and the appropriate number. If no arguments are specified or the arguments are not as expected, the program writes a usage message to stderr and exists with status 1.


```bash
# dispatch message to alu function
# suppose the arguments "word" means binary format value. If it is not, $(word input) will work
alu() {
	case $1 in
	sub) 
	    echo $(sub $2 $3)
	    exit 0
	    ;;
	testlt)
	    echo $(testlt $2)
        exit 0
	    ;;
	testge)
	    echo $(testge $2)
        exit 0
	    ;;
	testeq)
	    echo $(testeq $2)
	    # echo $(testeq $minword)
        exit 0
	    ;;
	abs)
	    echo $(abs $2)
        exit 0
	    ;;
	ash)
	    echo $(ash $2 $3)
        exit 0
	    ;;
	csh)
		echo $(csh $2 $3)
		exit 0
		;;
	lsh)
		echo $(lsh $2 $3)
		exit 0
		;;
	mask)
		echo $(mask $2 $3)
		exit 0
		;;
	and)
		echo $(and $2 $3)
		exit 0
		;;
	or)
		echo $(or $2 $3)
		exit 0
		;;
	xor)
		echo $(xor $2 $3)
		exit 0
		;;
	not)
		echo $(not $2)
		exit 0
		;;
	minus)
	    echo $(minus $2)
        exit 0
	    ;;
	add)
		echo $(add $2 $3)
		exit 0
		;;
	mul)
		echo $(mul $2 $3)
		exit 0
		;;
	div)
		echo $(div $2 $3)
		exit 0
		;;
	rmdr)
		echo $(rmdr $2 $3)
		exit 0
		;;
	decimalWord) #helper tool
		echo $(decimalWord $2)
		exit 0
		;;
	*)
	    usage
	    exit 1
	    ;;
	esac
}

# process message if called directly
if [ $app == "alu" ]; then
    echo $(alu $*)
fi

```
