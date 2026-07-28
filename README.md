```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Swasthya Care - Doctor Clinic</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-slate-50 font-sans text-slate-800 antialiased">

    <!-- Navigation Bar -->
    <nav class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex items-center space-x-2">
                    <div class="bg-teal-600 text-white p-2 rounded-lg">
                        <i class="fa-solid fa-hospital-user text-xl"></i>
                    </div>
                    <span class="text-xl font-bold text-teal-700">Swasthya Clinic</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="text-slate-600 hover:text-teal-600 font-medium">Home</a>
                    <a href="#services" class="text-slate-600 hover:text-teal-600 font-medium">Services</a>
                    <a href="#about" class="text-slate-600 hover:text-teal-600 font-medium">About Doctor</a>
                    <a href="#contact" class="text-slate-600 hover:text-teal-600 font-medium">Contact</a>
                </div>
                <div>
                    <a href="#appointment" class="bg-teal-600 text-white px-4 py-2 rounded-lg font-medium hover:bg-teal-700 transition">Book Appointment</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="bg-gradient-to-r from-teal-50 to-cyan-50 py-16 md:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
            <div>
                <span class="bg-teal-100 text-teal-800 text-xs font-semibold px-3 py-1 rounded-full uppercase tracking-wide">Trusted Healthcare</span>
                <h1 class="text-4xl md:text-5xl font-extrabold text-slate-900 mt-4 leading-tight">Aapki Sehat, Hamari Prathmikta</h1>
                <p class="text-slate-600 mt-4 text-lg">Experienced doctors aur modern medical facilities ke sath behtareen ilaaj paayein. Apni appointment abhi book karein.</p>
                <div class="mt-8 flex space-x-4">
                    <a href="#appointment" class="bg-teal-600 text-white px-6 py-3 rounded-xl font-medium shadow-lg hover:bg-teal-700 transition">Book Appointment</a>
                    <a href="#services" class="border border-teal-600 text-teal-700 px-6 py-3 rounded-xl font-medium hover:bg-teal-50 transition">Hamari Services</a>
                </div>
            </div>
            <div class="relative">
                <img src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=600&q=80" alt="Doctor Clinic" class="rounded-2xl shadow-xl w-full object-cover h-80 md:h-96" onerror="this.src='https://via.placeholder.com/600x400?text=Clinic+Image'">
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-16 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center">
                <h2 class="text-3xl font-bold text-slate-900">Hamari Medical Services</h2>
                <p class="text-slate-600 mt-2">Humari clinic mein milne wali pramukh suvidhayein</p>
            </div>
            <div class="mt-12 grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Service 1 -->
                <div class="p-6 bg-slate-50 rounded-xl border border-slate-100 hover:shadow-md transition">
                    <div class="w-12 h-12 bg-teal-100 text-teal-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-stethoscope"></i>
                    </div>
                    <h3 class="text-xl font-semibold text-slate-800">General Checkup</h3>
                    <p class="text-slate-600 mt-2">Samoohik swasthya parikshan aur bimariyo ki shuruaati jaanch.</p>
                </div>
                <!-- Service 2 -->
                <div class="p-6 bg-slate-50 rounded-xl border border-slate-100 hover:shadow-md transition">
                    <div class="w-12 h-12 bg-teal-100 text-teal-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-heart-pulse"></i>
                    </div>
                    <h3 class="text-xl font-semibold text-slate-800">Cardiology Care</h3>
                    <p class="text-slate-600 mt-2">Dil ki bimariyon ka visheshagya dwara parikshan aur salah.</p>
                </div>
                <!-- Service 3 -->
                <div class="p-6 bg-slate-50 rounded-xl border border-slate-100 hover:shadow-md transition">
                    <div class="w-12 h-12 bg-teal-100 text-teal-600 rounded-lg flex items-center justify-center text-xl mb-4">
                        <i class="fa-solid fa-pills"></i>
                    </div>
                    <h3 class="text-xl font-semibold text-slate-800">Pharmacy & Lab</h3>
                    <p class="text-slate-600 mt-2">Clinic ke andar hi dawaiyaan aur khoon ki jaanch ki suvidha.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Doctor Profile -->
    <section id="about" class="py-16 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
            <div>
                <img src="https://images.unsplash.com/photo-1559839734-2b71ea197ec2?auto=format&fit=crop&w=600&q=80" alt="Doctor Profile" class="rounded-2xl shadow-lg w-full object-cover h-80 md:h-96" onerror="this.src='https://via.placeholder.com/600x400?text=Doctor+Image'">
            </div>
            <div>
                <span class="text-teal-600 font-semibold uppercase tracking-wider text-sm">Lead Doctor</span>
                <h2 class="text-3xl font-bold text-slate-900 mt-2">Dr. Rajesh Sharma</h2>
                <p class="text-teal-700 font-medium mt-1">MBBS, MD - General Medicine (15+ Years Experience)</p>
                <p class="text-slate-600 mt-4">Dr. Rajesh Sharma apne marizon ke prati samarpit hain aur unka lakshya har vyakti ko behtareen medical care pradan karna hai. Unhone kai prestigious hospitals mein apni sevaein di hain.</p>
                <div class="mt-6 flex space-x-6">
                    <div>
                        <span class="block text-2xl font-bold text-teal-600">15+</span>
                        <span class="text-sm text-slate-500">Years Experience</span>
                    </div>
                    <div>
                        <span class="block text-2xl font-bold text-teal-600">5000+</span>
                        <span class="text-sm text-slate-500">Happy Patients</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Appointment Section -->
    <section id="appointment" class="py-16 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-teal-700 rounded-2xl shadow-xl overflow-hidden p-8 md:p-12 text-white">
                <div class="text-center mb-8">
                    <h2 class="text-3xl font-bold">Book an Appointment</h2>
                    <p class="text-teal-100 mt-2">Apna slot book karne ke liye neeche diya gaya form bharein.</p>
                </div>
                <form id="appointmentForm" class="space-y-4">
                    <div>
                        <label class="block text-sm font-medium mb-1">Aapka Naam</label>
                        <input type="text" id="patientName" required class="w-full px-4 py-3 rounded-lg text-slate-800 focus:outline-none focus:ring-2 focus:ring-teal-400" placeholder="Enter full name">
                    </div>
                    <div class="grid md:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-sm font-medium mb-1">Phone Number</label>
                            <input type="tel" id="patientPhone" required class="w-full px-4 py-3 rounded-lg text-slate-800 focus:outline-none focus:ring-2 focus:ring-teal-400" placeholder="Mobile number">
                        </div>
                        <div>
                            <label class="block text-sm font-medium mb-1">Appointment Date</label>
                            <input type="date" id="appointmentDate" required class="w-full px-4 py-3 rounded-lg text-slate-800 focus:outline-none focus:ring-2 focus:ring-teal-400">
                        </div>
                    </div>
                    <div>
                        <label class="block text-sm font-medium mb-1">Samasya / Reason</label>
                        <textarea id="patientReason" rows="3" class="w-full px-4 py-3 rounded-lg text-slate-800 focus:outline-none focus:ring-2 focus:ring-teal-400" placeholder="Apni pareshani likhein..."></textarea>
                    </div>
                    <button type="submit" class="w-full bg-white text-teal-700 font-bold py-3 rounded-lg hover:bg-teal-50 transition shadow-md">Confirm Appointment</button>
                </form>
                <!-- Success Message Box -->
                <div id="successMessage" class="hidden mt-6 p-4 bg-teal-800 text-teal-100 rounded-lg text-center font-medium">
                    Aapki appointment request successfully submit ho gayi hai! Hum jald hi aapse sampark karenge.
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact" class="bg-slate-900 text-slate-400 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-3 gap-8">
            <div>
                <h3 class="text-white text-lg font-bold mb-4">Swasthya Clinic</h3>
                <p>Aapke aur aapke parivar ke swasthya ke liye hum hamesha taiyar hain.</p>
            </div>
            <div>
                <h3 class="text-white text-lg font-bold mb-4">Contact Info</h3>
                <p><i class="fa-solid fa-location-dot mr-2"></i> Main Market, Near City Hospital, New Delhi</p>
                <p class="mt-2"><i class="fa-solid fa-phone mr-2"></i> +91 98765 43210</p>
                <p class="mt-2"><i class="fa-solid fa-envelope mr-2"></i> support@swasthyaclinic.com</p>
            </div>
            <div>
                <h3 class="text-white text-lg font-bold mb-4">Clinic Timings</h3>
                <p>Monday - Saturday: 9:00 AM - 8:00 PM</p>
                <p class="mt-2">Sunday: 10:00 AM - 2:00 PM (Emergency Only)</p>
            </div>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-8 pt-8 border-t border-slate-800 text-center text-sm">
            &copy; 2026 Swasthya Clinic. All rights reserved.
        </div>
    </footer>

    <!-- JavaScript for Form Handling -->
    <script>
        document.getElementById('appointmentForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('patientName').value;
            if(name) {
                document.getElementById('successMessage').classList.remove('hidden');
                document.getElementById('appointmentForm').reset();
                setTimeout(() => {
                    document.getElementById('successMessage').classList.add('hidden');
                }, 5000);
            }
        });
    </script>
</body>
</html>

```
