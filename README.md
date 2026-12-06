# Design-of-FIR-Filters-using-Hanning-window
#          DESIGN OF FIR DIGITAL FILTERS USING HANNING WINDOW
# AIM: 
          
  To generate design of FIR digital filters using HANNING window using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
#LPF:
~~~

clc;
clear;
close;

// FIR LOW PASS FILTER USING HANNING WINDOW

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));

wc_pi = evstr(input("Enter cutoff frequency (Wc/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N greater than or equal to 3");
end

if wc_pi <= 0 | wc_pi >= 1 then
    error("Enter cutoff frequency between 0 and 1");
end

// CUTOFF FREQUENCY
Wc = wc_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// ALPHA
alpha = (N-1)/2;

// INITIALIZE
hd = zeros(1,N);

// IDEAL LOW PASS FILTER
for q = 1:N

    x = n(q) - alpha;

    if x == 0 then
        hd(q) = Wc/%pi;
    else
        hd(q) = sin(Wc*x)/(%pi*x);
    end

end

// HANNING WINDOW
w = 0.5 - 0.5*cos(2*%pi*n/(N-1));

// FIR FILTER COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hanning Window w(n):");
disp(w);

disp("FIR LOW PASS FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(0);

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Low Pass Filter - Hanning Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for q = 1:M

    for m = 1:N
        H(q) = H(q) + h(m)*exp(-%i*omega(q)*(n(m)-alpha));
    end

end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Low Pass Filter - Frequency Response");
xgrid();
~~~
#HPF:
~~~

clc;
clear;
close;

// FIR HIGH PASS FILTER USING HANNING WINDOW

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));

wc_pi = evstr(input("Enter cutoff frequency (Wc/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N greater than or equal to 3");
end

if wc_pi <= 0 | wc_pi >= 1 then
    error("Enter cutoff frequency between 0 and 1");
end

// CUTOFF FREQUENCY
Wc = wc_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// CENTER VALUE
alpha = (N-1)/2;

// INITIALIZE
hd = zeros(1,N);

// IDEAL HIGH PASS FILTER
for q = 1:N

    x = n(q) - alpha;

    if x == 0 then
        hd(q) = 1 - Wc/%pi;
    else
        hd(q) = -sin(Wc*x)/(%pi*x);
    end

end

// HANNING WINDOW
w = 0.5 - 0.5*cos(2*%pi*n/(N-1));

// FIR FILTER COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hanning Window w(n):");
disp(w);

disp("FIR HIGH PASS FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(0);

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR High Pass Filter - Hanning Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for q = 1:M

    for m = 1:N
        H(q) = H(q) + h(m)*exp(-%i*omega(q)*(n(m)-alpha));
    end

end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR High Pass Filter - Frequency Response");
xgrid();
~~~

#BPF:
~~~

clc;
clear;
close;

// FIR BAND PASS FILTER USING HANNING WINDOW

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));

wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string"));

wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N greater than or equal to 3");
end

if wc1_pi <= 0 | wc2_pi >= 1 | wc1_pi >= wc2_pi then
    error("Enter valid cutoff frequencies");
end

// CUTOFF FREQUENCIES
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// ALPHA
alpha = (N-1)/2;

// INITIALIZE
hd = zeros(1,N);

// IDEAL BAND PASS FILTER
for q = 1:N

    x = n(q) - alpha;

    if x == 0 then
        hd(q) = (Wc2-Wc1)/%pi;
    else
        hd(q) = (sin(Wc2*x)-sin(Wc1*x))/(%pi*x);
    end

end

// HANNING WINDOW
w = 0.5 - 0.5*cos(2*%pi*n/(N-1));

// FIR FILTER COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hanning Window w(n):");
disp(w);

disp("FIR BAND PASS FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(0);

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Pass Filter - Hanning Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for q = 1:M

    for m = 1:N
        H(q) = H(q) + h(m)*exp(-%i*omega(q)*(n(m)-alpha));
    end

end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Pass Filter - Hanning Window");
xgrid();
~~~
#BSF:
~~~

clc;
clear;
close;

// FIR BAND STOP FILTER USING HANNING WINDOW

// USER INPUT
N = evstr(input("Enter number of samples N (odd): ", "string"));

wc1_pi = evstr(input("Enter lower cutoff frequency (Wc1/pi): ", "string"));

wc2_pi = evstr(input("Enter upper cutoff frequency (Wc2/pi): ", "string"));

// VALIDATION
if modulo(N,2) == 0 | N < 3 then
    error("Enter an odd value of N greater than or equal to 3");
end

if wc1_pi <= 0 | wc2_pi >= 1 | wc1_pi >= wc2_pi then
    error("Enter valid cutoff frequencies");
end

// CUTOFF FREQUENCIES
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// CENTER VALUE
alpha = (N-1)/2;

// INITIALIZE
hd = zeros(1,N);

// IDEAL BAND STOP FILTER
for q = 1:N

    x = n(q) - alpha;

    if x == 0 then
        hd(q) = 1 - (Wc2-Wc1)/%pi;
    else
        hd(q) = (sin(Wc1*x)-sin(Wc2*x))/(%pi*x);
    end

end

// HANNING WINDOW
w = 0.5 - 0.5*cos(2*%pi*n/(N-1));

// FIR FILTER COEFFICIENTS
h = hd .* w;

// DISPLAY RESULTS
disp("Sample index n:");
disp(n);

disp("Ideal impulse response hd(n):");
disp(hd);

disp("Hanning Window w(n):");
disp(w);

disp("FIR BAND STOP FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(0);

subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Stop Filter - Hanning Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for q = 1:M

    for m = 1:N
        H(q) = H(q) + h(m)*exp(-%i*omega(q)*(n(m)-alpha));
    end

end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Stop Filter - Hanning Window");
xgrid();
~~~

# OUTPUT for LPF,HPF,BPF, BSF
#LPF:
<img width="1916" height="837" alt="image" src="https://github.com/user-attachments/assets/ad287efe-189a-4d2e-9414-b0e3fe9dc42d" />

#HPF:
<img width="1916" height="1012" alt="image" src="https://github.com/user-attachments/assets/79b7a269-4096-4afe-a7cb-d7875c8545a1" />

#BPF:
<img width="1912" height="1012" alt="image" src="https://github.com/user-attachments/assets/59e15c04-deac-40b0-9cc0-74286cad1dd6" />

#BSF:
<img width="1915" height="1017" alt="image" src="https://github.com/user-attachments/assets/7100f702-76e0-4bce-90b1-15558c1844bf" />


# RESULT
Thus, The code for FIR low pass, high pass, band stop, band pass filter design was run successfully.
