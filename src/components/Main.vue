<script>
export default {
  data() {
    return {
      /* ---------------- HERO CARS ---------------- */
      cars: [
        { id: 1, name: "Toyota Fortuner", price: 3500, image: "https://images.unsplash.com/photo-1606664515524-ed2f786a0bd6?q=80&w=1600" },
        { id: 2, name: "Mitsubishi Montero", price: 3300, image: "https://images.unsplash.com/photo-1619767886558-efdc259cde1a?q=80&w=1600" },
        { id: 3, name: "Honda City", price: 1800, image: "https://images.unsplash.com/photo-1552519507-da3b142c6e3d?q=80&w=1600" }
      ],
      activeCar: 0,
      carInterval: null,

      /* ---------------- NAVIGATION ---------------- */
      currentPage: "Home",
      mobileMenuOpen: false,

      /* ---------------- BOOKING ---------------- */
      booking: { carId: null, pickup: "", return: "" },
      bookings: [],

      /* ---------------- CONTACT ---------------- */
      contact: { name: "", email: "", message: "" }
    }
  },

  mounted() {
    this.startCarRotation();
    const saved = localStorage.getItem("carBookings");
    if (saved) this.bookings = JSON.parse(saved);
  },

  beforeUnmount() {
    clearInterval(this.carInterval);
  },

  computed: {
    selectedCar() {
      return this.cars.find(car => car.id === this.booking.carId)
    },
    totalDays() {
      if (!this.booking.pickup || !this.booking.return) return 0;
      const start = new Date(this.booking.pickup);
      const end = new Date(this.booking.return);
      const diff = (end - start) / (1000 * 60 * 60 * 24);
      return diff > 0 ? diff : 0;
    },
    totalPrice() {
      if (!this.selectedCar) return 0;
      return this.totalDays * this.selectedCar.price;
    }
  },

  methods: {
    startCarRotation() {
      this.carInterval = setInterval(() => {
        this.activeCar = (this.activeCar + 1) % this.cars.length;
      }, 4000);
    },

    saveBookings() {
      localStorage.setItem("carBookings", JSON.stringify(this.bookings))
    },

    isCarAvailable() {
      return !this.bookings.some(b => {
        if (b.carId !== this.booking.carId) return false;
        const newStart = new Date(this.booking.pickup)
        const newEnd = new Date(this.booking.return)
        const existingStart = new Date(b.pickup)
        const existingEnd = new Date(b.return)
        return newStart <= existingEnd && newEnd >= existingStart
      })
    },

    confirmBooking() {
      if (!this.booking.carId || !this.booking.pickup || !this.booking.return) {
        alert("Please complete booking details.");
        return;
      }
      if (this.totalDays <= 0) {
        alert("Invalid dates.");
        return;
      }
      if (!this.isCarAvailable()) {
        alert("Car is already booked for selected dates.");
        return;
      }
      const newBooking = {
        id: Date.now(),
        carId: this.booking.carId,
        carName: this.selectedCar.name,
        pickup: this.booking.pickup,
        return: this.booking.return,
        total: this.totalPrice
      }
      this.bookings.push(newBooking);
      this.saveBookings();
      alert("Booking Confirmed!");
      this.booking = { carId: null, pickup: "", return: "" };
    },

    cancelBooking(id) {
      this.bookings = this.bookings.filter(b => b.id !== id)
      this.saveBookings();
    },

    toggleMenu() {
      this.mobileMenuOpen = !this.mobileMenuOpen;
    },

    navigate(page) {
      this.currentPage = page;
      this.mobileMenuOpen = false;
      const section = document.getElementById(page.toLowerCase());
      if (section) section.scrollIntoView({ behavior: "smooth" });
    }
  }
}
</script>

<template>
  <div class="bg-gray-950 text-gray-100 min-h-screen">

    <!-- NAVBAR -->
    <nav class="bg-gray-900 fixed w-full z-50 shadow-lg">
      <div class="flex justify-between items-center px-6 py-4 max-w-7xl mx-auto">
        <h1 class="text-2xl font-bold text-yellow-400 cursor-pointer" @click="navigate('Home')">Lyka's Car Rental</h1>

        <!-- DESKTOP MENU -->
        <div class="hidden md:flex space-x-8">
          <button @click="navigate('Home')"
            :class="currentPage === 'Home' ? 'text-yellow-400 font-bold' : 'hover:text-yellow-400 transition'">Home</button>
          <button @click="navigate('Bookings')"
            :class="currentPage === 'Bookings' ? 'text-yellow-400 font-bold' : 'hover:text-yellow-400 transition'">Bookings</button>
          <button @click="navigate('Services')"
            :class="currentPage === 'Services' ? 'text-yellow-400 font-bold' : 'hover:text-yellow-400 transition'">Services</button>
          <button @click="navigate('Contact')"
            :class="currentPage === 'Contact' ? 'text-yellow-400 font-bold' : 'hover:text-yellow-400 transition'">Contact</button>
        </div>

        <!-- MOBILE HAMBURGER -->
        <button @click="toggleMenu" class="md:hidden text-yellow-400">
          <svg v-if="!mobileMenuOpen" xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24"
            stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24"
            stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- MOBILE MENU -->
      <transition name="slide">
        <div v-if="mobileMenuOpen" class="md:hidden bg-gray-950 px-6 pb-6 space-y-4 text-center">
          <button @click="navigate('Home')" class="block w-full hover:text-yellow-400">Home</button>
          <button @click="navigate('Bookings')" class="block w-full hover:text-yellow-400">Bookings</button>
          <button @click="navigate('Services')" class="block w-full hover:text-yellow-400">Services</button>
          <button @click="navigate('Contact')" class="block w-full hover:text-yellow-400">Contact</button>
        </div>
      </transition>
    </nav>

    <!-- HERO -->
    <section id="home" class="relative h-[90vh] flex items-center justify-center overflow-hidden">
      <transition name="fade" mode="out-in">
        <img :key="activeCar" :src="cars[activeCar].image"
          class="absolute inset-0 w-full h-full object-cover transition-all duration-1000" />
      </transition>
      <div class="absolute inset-0 bg-black/50"></div>
      <div class="relative z-10 text-center px-6 space-y-6">
        <h1
          class="text-5xl md:text-6xl font-extrabold bg-gradient-to-r from-yellow-400 via-orange-400 to-red-500 bg-clip-text text-transparent">
          Drive Tagum in Style
        </h1>
        <p class="text-xl md:text-2xl text-gray-200">Premium car rentals for every journey.</p>

        <!-- BOOKING FORM -->
        <div
          class="bg-gray-900 p-6 rounded-3xl shadow-lg max-w-3xl mx-auto flex flex-col md:flex-row gap-4 items-center mt-6">
          <select v-model="booking.carId" class="flex-1 px-4 py-2 rounded-lg bg-gray-800 text-white">
            <option disabled value="">Select Car</option>
            <option v-for="car in cars" :key="car.id" :value="car.id">{{ car.name }}</option>
          </select>
          <input type="date" v-model="booking.pickup" class="flex-1 px-4 py-2 rounded-lg bg-gray-800 text-white" />
          <input type="date" v-model="booking.return" class="flex-1 px-4 py-2 rounded-lg bg-gray-800 text-white" />
          <button @click="confirmBooking"
            class="bg-yellow-400 text-black px-6 py-2 rounded-lg hover:scale-105 transition font-bold">Book Now</button>
        </div>
      </div>
    </section>

    <!-- STATS -->
    <section class="py-20 bg-gray-800 text-center">
      <div class="max-w-6xl mx-auto grid md:grid-cols-3 gap-10">
        <div class="transform hover:scale-105 transition duration-500">
          <h3 class="text-5xl font-extrabold text-yellow-400">1,200+</h3>
          <p class="text-gray-300 mt-2">Happy Customers</p>
        </div>
        <div class="transform hover:scale-105 transition duration-500">
          <h3 class="text-5xl font-extrabold text-yellow-400">10+</h3>
          <p class="text-gray-300 mt-2">Years Experience</p>
        </div>
        <div class="transform hover:scale-105 transition duration-500">
          <h3 class="text-5xl font-extrabold text-yellow-400">5</h3>
          <p class="text-gray-300 mt-2">Locations Available</p>
        </div>
      </div>
    </section>

    <!-- BOOKINGS SECTION -->
    <section id="bookings" v-if="bookings.length" class="py-12 max-w-5xl mx-auto">
      <h2 class="text-3xl font-bold text-yellow-400 mb-6 text-center">My Bookings</h2>
      <div v-for="b in bookings" :key="b.id" class="bg-gray-900 p-6 rounded-xl mb-4 flex justify-between items-center">
        <div>
          <p class="font-bold">{{ b.carName }}</p>
          <p>{{ b.pickup }} → {{ b.return }}</p>
          <p class="text-yellow-400 font-semibold">₱ {{ b.total.toLocaleString() }}</p>
        </div>
        <button @click="cancelBooking(b.id)" class="bg-red-500 px-4 py-2 rounded-lg">Cancel</button>
      </div>
    </section>

    <!-- SERVICES -->
    <section id="services" class="py-12 max-w-6xl mx-auto">
      <h2 class="text-3xl font-bold text-yellow-400 mb-6 text-center">Our Services</h2>
      <div class="grid md:grid-cols-3 gap-6">
        <div class="bg-gray-900 p-6 rounded-2xl shadow-lg text-center hover:scale-105 transition">
          <h3 class="font-bold text-xl mb-2">Daily Rentals</h3>
          <p>Flexible daily rental packages.</p>
        </div>
        <div class="bg-gray-900 p-6 rounded-2xl shadow-lg text-center hover:scale-105 transition">
          <h3 class="font-bold text-xl mb-2">Corporate Leasing</h3>
          <p>Long-term leasing solutions for businesses.</p>
        </div>
        <div class="bg-gray-900 p-6 rounded-2xl shadow-lg text-center hover:scale-105 transition">
          <h3 class="font-bold text-xl mb-2">Airport Transfers</h3>
          <p>Pick-up and drop-off services.</p>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="py-12 max-w-3xl mx-auto">
      <h2 class="text-3xl font-bold text-yellow-400 mb-6 text-center">Contact Us</h2>
      <form @submit.prevent="alert('Message sent!')" class="bg-gray-900 p-8 rounded-2xl shadow-lg space-y-4">
        <input v-model="contact.name" type="text" placeholder="Full Name"
          class="w-full px-4 py-2 rounded-lg bg-gray-800" />
        <input v-model="contact.email" type="email" placeholder="Email"
          class="w-full px-4 py-2 rounded-lg bg-gray-800" />
        <textarea v-model="contact.message" rows="5" placeholder="Your Message"
          class="w-full px-4 py-2 rounded-lg bg-gray-800"></textarea>
        <button type="submit"
          class="w-full bg-yellow-400 text-black font-bold py-2 rounded-lg hover:scale-105 transition">Send
          Message</button>
      </form>
    </section>

    <!-- FOOTER -->
    <footer class="bg-gray-950 text-gray-400 py-12 mt-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-6 grid md:grid-cols-3 gap-8">
        <div>
          <h3 class="text-xl font-extrabold text-yellow-400 mb-4">Lyka's Car Rental</h3>
          <p>Premium car rental services in Tagum City. Safe, affordable, and reliable vehicles.</p>
        </div>
        <div>
          <h3 class="text-lg font-bold text-white mb-4">Quick Links</h3>
          <ul class="space-y-2">
            <li><button @click="navigate('Home')" class="hover:text-yellow-400">Home</button></li>
            <li><button @click="navigate('Bookings')" class="hover:text-yellow-400">Bookings</button></li>
            <li><button @click="navigate('Services')" class="hover:text-yellow-400">Services</button></li>
            <li><button @click="navigate('Contact')" class="hover:text-yellow-400">Contact</button></li>
          </ul>
        </div>
        <div>
          <h3 class="text-lg font-bold text-white mb-4">Location</h3>
          <p>Tagum City, Davao del Norte</p>
          <p>Email: info@lyka'scar.com</p>
          <p>Phone: +63 912 345 6789</p>
        </div>
      </div>
      <div class="text-center text-gray-600 mt-8 border-t border-gray-800 pt-6 text-sm">
        © 2026 Lyka's Car Rental. All rights reserved.
      </div>
    </footer>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.8s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>