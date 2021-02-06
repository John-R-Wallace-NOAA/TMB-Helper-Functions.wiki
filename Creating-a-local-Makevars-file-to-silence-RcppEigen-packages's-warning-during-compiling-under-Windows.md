## Creating a local Makevars file to silence RcppEigen packages's warning during compiling under Windows

Under Linux using the flag '-Wno-ignored-attributes' in a Makevars file prevents the extreme RcppEigen package's warnings during compiling:

Here is an example for a Linux server running CentOS:
    
     CXX14FLAGS=-O3 -mtune=native -march=native -Wno-unused-variable -Wno-unused-function -DBOOST_PHOENIX_NO_VARIADIC_EXPRESSION
     CXX14=g++

[@mkapur](https://github.com/mkapur) gives another example above.  

The location R looks for the user ‘Makevars’ file (often Makevars.win64 under Windows) is found with:

      tools::makevars_user()



Under Windows, neither adding '-Wno-ignored-attributes' in the Makeconf file nor in the Makevars.win64 file works consistently since tools:::.shlib_internal() adds the 'all warnings', '-Wall', flag to the compile call.

However, I have found that creating a local Makevars does work.

Under Win-R the excess RcppEigen package's warnings can be seen by running:

     library(TMB)
     
     file.copy(file.path(paste0(R.home(), '/library/TMB/examples/simple.cpp')), '.')
     file.copy(file.path(paste0(R.home(), '/library/TMB/examples/simple.R')), '.')
     
     compile('simple.cpp')

Creating a local Makevars without the '-Wall' flag using the code below removes all the warnings and works great for everything I tried except the 'simple' example. For the 'simple' example an 'aggressive loop optimizations' warning still persists (at least on my system):


    file.remove('simple.o')
    file.remove('simple.dll')
         
    # Create a local 'Makevars' file without the all warnings, '-Wall', flag  
    V <- 'simple'
    xF <- ""  # Extra flags
    Ri <- paste0(R.home(), '/include')
    Ti <- system.file("include", package = "TMB")
    Arch <- paste0(R.home(), '/bin', Sys.getenv("R_ARCH"))
         
    sink('Makevars')
       cat(paste0('\n\n', V, '.o: ', V, '.cpp\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -I"', Ri, '" -DNDEBUG -I"', Ti, '" -DTMB_SAFEBOUNDS -DLIB_UNLOAD=R_unload_', V, 
                  ' -DTMB_LIB_INIT=R_init_', V, ' -O2 -mfpmath=sse -msse2 -mstackrealign -c ', xF, ' ', V, '.cpp -o ', V, '.o\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -shared -s -static-libgcc -o ', V, '.dll ',  V, '.o -L', Arch,' -lR\n')) 
    sink()
          
     compile('simple.cpp')

   However, this gives an opportunity to demonstrate the use of 'xf'. The 'aggressive loop optimizations' warnings can be removed by adding the '-Wno-aggressive-loop-optimizations' flag:
   
     file.remove('simple.o')
     file.remove('simple.dll')
     
     # Create a local 'Makevars' file without the all warnings, '-Wall', flag, but adding '-Wno-aggressive-loop-optimizations'
    V <- 'simple'
    xF <- '-Wno-aggressive-loop-optimizations'  # Extra flags
    Ri <- paste0(R.home(), '/include')
    Ti <- system.file("include", package = "TMB")
    Arch <- paste0(R.home(), '/bin', Sys.getenv("R_ARCH"))
         
    sink('Makevars')
       cat(paste0('\n\n', V, '.o: ', V, '.cpp\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -I"', Ri, '" -DNDEBUG -I"', Ti, '" -DTMB_SAFEBOUNDS -DLIB_UNLOAD=R_unload_', V, 
                  ' -DTMB_LIB_INIT=R_init_', V, ' -O2 -mfpmath=sse -msse2 -mstackrealign -c ', xF, ' ', V, '.cpp -o ', V, '.o\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -shared -s -static-libgcc -o ', V, '.dll ',  V, '.o -L', Arch,' -lR\n')) 
    sink()
     
     compile('simple.cpp')

And we are left with no warnings.

Now that the compile options are easily seen in the main code, adding options using 'xf' (e.g. diagnostic flags) or hand editing the compile options becomes easy.

I have used this method to write a Window's version of runExample();  [runExampleWin](https://github.com/John-R-Wallace-NOAA/TMB-Helper-Functions/tree/master/R) also utilizes dyn.unload() when the clean argument is TRUE. This makes re-compiling easier. The [README.md](https://github.com/John-R-Wallace-NOAA/TMB-Helper-Functions) shows some examples.


I learned about the GCC command line options here:

     http://tigcc.ticalc.org/doc/comopts.html#SEC4

Also, the make utility needs tabs (\t) in the Makevars file, so make sure your text editor does not change the tabs to spaces:

    https://unix.stackexchange.com/questions/125757/make-complains-missing-separator-did-you-mean-tab




      
 