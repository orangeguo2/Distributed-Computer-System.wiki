Implement ALU function with bash script.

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