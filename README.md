import RPi.GPIO as GPIO
import time
import cv2
import os
import requests
from datetime import datetime
from ultralytics import YOLO

# -----------------------------
# GPIO SETUP
# -----------------------------
IR_PIN = 17

RED = 22
YELLOW = 23
GREEN = 24

GPIO.setmode(GPIO.BCM)

GPIO.setup(IR_PIN, GPIO.IN)
GPIO.setup(RED, GPIO.OUT)
GPIO.setup(YELLOW, GPIO.OUT)
GPIO.setup(GREEN, GPIO.OUT)

# -----------------------------
# FOLDERS
# -----------------------------
CAPTURE_DIR = "captured"
VIOLATION_DIR = "violations"

os.makedirs(CAPTURE_DIR, exist_ok=True)
os.makedirs(VIOLATION_DIR, exist_ok=True)

# -----------------------------
# CAMERA
# -----------------------------
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("❌ Camera not working")
    exit()

# -----------------------------
# LOAD YOLO
# -----------------------------
model = YOLO("yolov8n.pt")

# -----------------------------
# WHATSAPP SETTINGS
# -----------------------------
PHONE = "91XXXXXXXXXX"
API_KEY = "YOUR_API_KEY"

def send_whatsapp(msg):
    url = f"https://api.callmebot.com/whatsapp.php?phone={PHONE}&text={msg}&apikey={API_KEY}"
    try:
        requests.get(url)
        print("📲 WhatsApp Sent")
    except:
        print("❌ WhatsApp Failed")

# -----------------------------
# TRAFFIC LIGHT FUNCTIONS
# -----------------------------
def red():
    GPIO.output(RED, True)
    GPIO.output(YELLOW, False)
    GPIO.output(GREEN, False)

def yellow():
    GPIO.output(RED, False)
    GPIO.output(YELLOW, True)
    GPIO.output(GREEN, False)

def green():
    GPIO.output(RED, False)
    GPIO.output(YELLOW, False)
    GPIO.output(GREEN, True)

green()
print("✅ System Ready")

last_time = 0
cooldown = 3

# -----------------------------
# MAIN LOOP
# -----------------------------
try:
    while True:
        sensor = GPIO.input(IR_PIN)

        if sensor == 0:
            now = time.time()

            if now - last_time > cooldown:
                print("🚗 Vehicle Detected")

                # RED LIGHT
                red()
                time.sleep(1)

                ret, frame = cap.read()

                if not ret:
                    print("❌ Camera Error")
                    continue

                timestamp = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
                img_path = os.path.join(CAPTURE_DIR, f"img_{timestamp}.jpg")
                cv2.imwrite(img_path, frame)

                print(f"📸 Image Saved: {img_path}")

                # YOLO DETECTION
                results = model(frame)

                person = False
                motorcycle = False

                for r in results:
                    for box in r.boxes:
                        label = r.names[int(box.cls[0])]

                        if label == "person":
                            person = True
                        elif label == "motorcycle":
                            motorcycle = True

                # VIOLATION LOGIC
                if person and motorcycle:
                    print("🚨 Possible Helmet Violation")

                    v_path = os.path.join(VIOLATION_DIR, f"violation_{timestamp}.jpg")
                    cv2.imwrite(v_path, frame)

                    send_whatsapp(f"🚨 Traffic Violation Detected at {timestamp}")

                else:
                    print("✅ No violation")

                # SHOW IMAGE
                cv2.imshow("Frame", frame)
                cv2.waitKey(1000)

                # YELLOW → GREEN
                yellow()
                time.sleep(1)

                green()
                print("🟢 Ready\n")

                last_time = now

        time.sleep(0.2)

except KeyboardInterrupt:
    print("\n🛑 Stopped")

finally:
    cap.release()
    cv2.destroyAllWindows()
    GPIO.cleanup()
    print("✅ Clean Exit")
