<template>
  <div class="min-h-screen flex items-center justify-center">
    <div class="bg-gray-200 rounded-2xl px-10 py-8 w-full max-w-sm">
      <h2 class="text-center font-semibold text-blue-900 mb-6 underline">
        SIGN IN
      </h2>

      <form class="space-y-4">
        <div>
          <label class="block text-sm font-semibold text-blue-900 mb-1"
            >Email</label
          >
          <input
            type="email"
            class="w-full px-4 py-2 rounded-md focus:outline-none bg-white text-sm"
            placeholder="Enter your email"
          />
        </div>

        <div>
          <label class="block text-sm font-semibold text-blue-900 mb-1"
            >Password</label
          >
          <input
            type="password"
            class="w-full px-4 py-2 rounded-md focus:outline-none bg-white text-sm"
            placeholder="Enter your password"
          />
        </div>

        <button
          type="submit"
          class="bg-blue-900 text-white px-6 py-2 rounded-md font-semibold w-full"
        >
        Sign In
        </button>
      </form>
    </div>
  </div>
</template>
