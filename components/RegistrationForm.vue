<template>
  <section class="p-8 bg-gray-50 rounded-lg shadow max-w-lg mx-auto mt-10">
    <h2 class="text-2xl font-semibold mb-4 text-center text-gray-700">
      Student Registration
    </h2>

    <form class="space-y-4" @submit.prevent="submitForm">
      <!-- Full Name -->
      <input
        v-model="fullName"
        type="text"
        placeholder="Full Name"
        class="w-full p-2 border rounded"
        required
      />

      <!-- ID Number -->
      <input
        v-model="idNumber"
        type="text"
        placeholder="ID Number"
        class="w-full p-2 border rounded"
        required
      />

      <!-- KCSE Year -->
      <input
        v-model="kcseYear"
        type="number"
        placeholder="KCSE Year"
        class="w-full p-2 border rounded"
        required
      />

      <!-- Preferred Course -->
      <select
        v-model="preferredCourse"
        class="w-full p-2 border rounded"
        required
      >
        <option disabled value="">-- Select Preferred Course --</option>
        <option value="BSc Information Sciences">BSc Information Sciences</option>
        <option value="BSc Computer Science">BSc Computer Science</option>
        <option value="BSc Information Technology">BSc Information Technology</option>
      </select>

      <!-- Email -->
      <input
        v-model="email"
        type="email"
        placeholder="Email Address"
        class="w-full p-2 border rounded"
        required
      />

      <!-- Phone -->
      <input
        v-model="phone"
        type="text"
        placeholder="Phone Number"
        class="w-full p-2 border rounded"
        required
      />

      <!-- Submit Button -->
      <button
        type="submit"
        class="bg-blue-600 text-white w-full py-2 rounded hover:bg-blue-700 transition flex items-center justify-center"
        :disabled="loading"
      >
        <span v-if="!loading">Register</span>
        <span v-else class="flex items-center gap-2">
          <svg
            class="animate-spin h-5 w-5 text-white"
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
          >
            <circle
              class="opacity-25"
              cx="12"
              cy="12"
              r="10"
              stroke="currentColor"
              stroke-width="4"
            ></circle>
            <path
              class="opacity-75"
              fill="currentColor"
              d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 100 16v-4l-3 3 3 3v-4a8 8 0 01-8-8z"
            ></path>
          </svg>
          Submitting...
        </span>
      </button>

      <!-- Feedback message -->
      <p v-if="message" class="text-center text-sm mt-3" :class="messageColor">
        {{ message }}
      </p>
    </form>
  </section>
</template>

<script setup>
import { ref } from 'vue'

// Form data
const fullName = ref('')
const idNumber = ref('')
const kcseYear = ref('')
const preferredCourse = ref('')
const email = ref('')
const phone = ref('')
const message = ref('')
const messageColor = ref('')
const loading = ref(false)

// Backend URL — make sure folder and file match exactly
const BACKEND_URL = 'http://localhost/profile_backend/routes/register.php'

const submitForm = async () => {
  if (loading.value) return
  loading.value = true
  message.value = ''
  messageColor.value = ''

  try {
    // Payload keys MUST match backend variable names
    const payload = {
      full_name: fullName.value,
      id_number: idNumber.value,
      kcse_year: kcseYear.value,
      preferred_course: preferredCourse.value,
      email: email.value,
      phone: phone.value
    }

    console.log('Sending payload:', JSON.stringify(payload))

    const response = await fetch(BACKEND_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })

    const data = await response.json()
    console.log('Backend response:', data)

    if (data.status === 'success' || (data.message && data.message.includes('success'))) {
      message.value = data.message || '🎉 Registration successful!'
      messageColor.value = 'text-green-600'

      // Reset form
      fullName.value = ''
      idNumber.value = ''
      kcseYear.value = ''
      preferredCourse.value = ''
      email.value = ''
      phone.value = ''
    } else {
      message.value = data.message || '⚠️ Registration failed. Try again.'
      messageColor.value = 'text-red-600'
    }
  } catch (error) {
    console.error('Error:', error)
    message.value =
      '❌ Could not connect to backend. Make sure XAMPP is running and backend route is correct.'
    messageColor.value = 'text-red-600'
  } finally {
    loading.value = false
  }
}
</script>
