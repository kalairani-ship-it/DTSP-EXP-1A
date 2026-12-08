# DISCRETE-FOURIER-TRANSFORM
# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 

To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
~~~
clc;
clear;
close;

// DISCRETE FOURIER TRANSFORM USING DIRECT METHOD

// Input signal
x = [1 2 3 4 5 6 7 8];

N = length(x);

// Initialize DFT
X = zeros(1,N);

// DFT Calculation
for k = 0:N-1
    for n = 0:N-1
        X(k+1) = X(k+1) + ...
        x(n+1)*exp(-%i*2*%pi*k*n/N);
    end
end

// Display DFT
disp("Input Signal:");
disp(x);

disp("DFT Coefficients:");
disp(X);

disp("Magnitude Spectrum:");
disp(abs(X));

disp("Phase Spectrum:");
disp(atan(imag(X),real(X)));

// Plot Input Signal
scf(1);
clf();

subplot(3,1,1);
plot2d3(0:N-1,x);
xtitle("Input Signal","n","Amplitude");
xgrid();

// Magnitude Spectrum
subplot(3,1,2);
plot2d3(0:N-1,abs(X));
xtitle("Magnitude Spectrum using Direct DFT","Frequency Index","Magnitude");
xgrid();

// Phase Spectrum
subplot(3,1,3);
plot2d3(0:N-1,atan(imag(X),real(X)));
xtitle("Phase Spectrum using Direct DFT","Frequency Index","Phase");
xgrid();

disp("DFT using Direct Method completed successfully.");


clc;
clear;
close;

// DISCRETE FOURIER TRANSFORM USING FFT

// Input signal
x = [1 2 3 4 5 6 7 8];

N = length(x);

// FFT Calculation
X = fft(x);

// Display FFT
disp("Input Signal:");
disp(x);

disp("DFT Coefficients using FFT:");
disp(X);

disp("Magnitude Spectrum:");
disp(abs(X));

disp("Phase Spectrum:");
disp(atan(imag(X),real(X)));

// Plot Input Signal
scf(1);
clf();

subplot(3,1,1);
plot2d3(0:N-1,x);
xtitle("Input Signal","n","Amplitude");
xgrid();

// Magnitude Spectrum
subplot(3,1,2);
plot2d3(0:N-1,abs(X));
xtitle("Magnitude Spectrum using FFT","Frequency Index","Magnitude");
xgrid();

// Phase Spectrum
subplot(3,1,3);
plot2d3(0:N-1,atan(imag(X),real(X)));
xtitle("Phase Spectrum using FFT","Frequency Index","Phase");
xgrid();

disp("DFT using FFT Method completed successfully.");



~~~
# OUTPUT: 
<img width="723" height="575" alt="Screenshot 2026-12-08 180333" src="https://github.com/user-attachments/assets/3c26fc4b-ad11-4a12-885d-0e1029a8e198" />
<img width="711" height="577" alt="image" src="https://github.com/user-attachments/assets/6e099002-6629-4558-b36b-083fefec79fa" />


# RESULT: 
Thus ,the Discrete Fourier Transform and fast Fourier Transform of the given sequence wad obtained and its magnitude and phase spectrum were plotted.
