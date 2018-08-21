Build R Environment by conda

`conda install -c r r`

Somehow the compiler is not installed into the environment. To solve this:
`conda install gxx_linux-64` && `conda install gfortran_linux-64`

To install truncnorm package (the package required by hj): 
```
install.packages("devtools")
library("devtools")
install_github("olafmersmann/truncnorm")
```
Meanwhile libssl-dev is needed to be installed.

Issues:
```
Installation failed: error setting certificate verify locations:
  CAfile: microsoft-r-cacert.pem
  CApath: none
```
Solve:
```
install.packages(c("curl", "httr"))
Sys.setenv(CURL_CA_BUNDLE="/path/to/microsoft-r-cacert.pem")
# find / -name microsoft-r-cacert.pem
```