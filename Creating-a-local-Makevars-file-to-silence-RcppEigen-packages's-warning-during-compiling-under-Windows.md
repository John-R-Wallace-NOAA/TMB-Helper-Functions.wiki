Under Linux using the flag '-Wno-ignored-attributes' in a Makevars file prevents the extreme RcppEigen packages's warnings during compiling:

Here is an example for a Linux server running CentOS:
    
     CXX14FLAGS=-O3 -mtune=native -march=native -Wno-unused-variable -Wno-unused-function -DBOOST_PHOENIX_NO_VARIADIC_EXPRESSION
     CXX14=g++

[@mkapur](https://github.com/mkapur) gives another example above.  

The location R looks for the user ‘Makevars’ file (often Makevars.win64 under Windows) is found with:

      tools::makevars_user()



Under Windows, neither adding '-Wno-ignored-attributes' in the Makeconf file nor in the Makevars.win64 file works consistently since tools:::.shlib_internal() adds the all warnings, '-Wall', flag to the compile call.

However, I have found that creating a local Makevars does work.

Under Win-R the excess RcppEigen packages's warnings can be seen by running:

     library(TMB)
     
     file.copy(file.path(paste0(R.home(), '/library/TMB/examples/simple.cpp')), '.')
     file.copy(file.path(paste0(R.home(), '/library/TMB/examples/simple.R')), '.')
     
     compile('simple.cpp')

However, creating a local Makevars without the '-Wall' flag usually removes all warnings, however for the 'simple' example an 'aggressive loop optimizations' warning still persists (at least on my system):


     file.remove('simple.o')
     file.remove('simple.dll')
         
     # Create a local 'Makevars' file without the all warnings, '-Wall', flag  
     V <- 'simple'
     Ri <- file.path(paste0(R.home(), '/include'))
     Ti <- file.path(paste0(R.home(), '/library/TMB/include'))
     x64 <- file.path(paste0(R.home(), '/bin/x64'))
          
     sink("Makevars")
       cat(paste0('\n\n', V, '.o: ', V, '.cpp\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -I"', Ri, '" -DNDEBUG -I"', Ti, '" -DTMB_SAFEBOUNDS -DLIB_UNLOAD=R_unload_', V, 
                  ' -DTMB_LIB_INIT=R_init_', V, ' -O2 -mfpmath=sse -msse2 -mstackrealign -c ', V, '.cpp -o ', V, '.o\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -shared -s -static-libgcc -o ', V, '.dll ',  V, '.o -L', x64,' -lR\n')) 
     sink()
          
     compile('simple.cpp')

   The 'aggressive loop optimizations' warnings can be removed by adding the -Wno-aggressive-loop-optimizations flag:
   
     file.remove('simple.o')
     file.remove('simple.dll')
     
     # Create a local 'Makevars' file without the all warnings, '-Wall', flag, but adding '-Wno-aggressive-loop-optimizations'
     V <- 'simple'
     Ri <- file.path(paste0(R.home(), '/include'))
     Ti <- file.path(paste0(R.home(), '/library/TMB/include'))
     x64 <- file.path(paste0(R.home(), '/bin/x64'))
          
     sink("Makevars")
       cat(paste0('\n\n', V, '.o: ', V, '.cpp\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -I"', Ri, '" -DNDEBUG -I"', Ti, '" -DTMB_SAFEBOUNDS -DLIB_UNLOAD=R_unload_', V, 
              ' -DTMB_LIB_INIT=R_init_', V, ' -O2 -mfpmath=sse -msse2 -mstackrealign -c -Wno-aggressive-loop-optimizations ', V, '.cpp -o ', V, '.o\n'))
       cat(paste0('\tC:/rtools40/mingw64/bin/g++ -std=gnu++11 -shared -s -static-libgcc -o ', V, '.dll ',  V, '.o -L', x64,' -lR\n')) 
     sink()
     
     compile('simple.cpp')

And we are left with no warnings.

Now that the compile options are easily seen in the main code, changing options becomes easy, e.g. adding diagnostic flags.

I learned about the GCC command line options here:

     http://tigcc.ticalc.org/doc/comopts.html#SEC4





      
 