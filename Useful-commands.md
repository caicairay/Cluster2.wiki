`set` useful for manage environment variables


`ls -d <path>*/ |xargs -n 1 cp <file>` copy <file> into all the directory under <path>

`find <path> -name <file>|xargs -n 1 -P 0 python` run python scripts in parallel

`find <path> -name <file>|wc -l` count number of output