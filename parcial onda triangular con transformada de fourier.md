from machine import Pin, PWM, ADC
from ulab import numpy as np
from ulab import fft
import utime

#PWM para generar onda triangular
pwm = PWM(Pin(15))
pwm.freq(1000)

#ADC para muestreo
adc = ADC(Pin(26))

#Parámetros
steps = 50
delay = 50  # ms
max_duty = 65535
fs = 1000   # Frecuencia de muestreo estimada (Hz)
N = 64      # Número de muestras para FFT (potencia de 2)

#Generar onda triangular (una vez)
def triangularwaveonce():
    buffer = []
    # Subida
    for i in range(steps):
        duty = int((i / steps) * max_duty)
        pwm.duty_u16(duty)
        utime.sleep_ms(delay)
    # Bajada
    for i in range(steps, -1, -1):
        duty = int((i / steps) * max_duty)
        pwm.duty_u16(duty)
        utime.sleep_ms(delay)

#Muestreo de señal desde ADC
def sample_signal(n: int) -> np.ndarray:
    samples = []
    for _ in range(n):
        value = adc.read_u16()
        samples.append(value)
        utime.sleepus(int(1000_000 / fs))  # Delay para simular fs
    return np.array(samples)

#FFT y visualización
def analyze_fft(signal: np.ndarray):
    spectrum = fft.fft(signal)
    magnitudes = np.abs(spectrum)
    print("Frecuencia (Hz) | Magnitud")
    for i in range(N // 2):
        freq = i * fs / N
        print("{:>8.1f} Hz     | {:.2f}".format(freq, magnitudes[i]))

Ejecutar
print("Generando onda triangular...")
triangularwaveonce()

print("Muestreando señal...")
signal = sample_signal(N)

print("Analizando FFT...")
analyze_fft(signal)