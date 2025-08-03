<script setup lang="ts">
import { RouterView } from "vue-router";
import {
  Gauge,
  ClipboardClock,
  UserRound,
  ReceiptText,
  Users,
  CircleUser,
  LogOut,
} from "lucide-vue-next";
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <div class="flex flex-1">
      <aside class="w-60">
        <nav class="sticky p-8 top-0 bg-slate-100 h-screen">
          <ul class="flex flex-col gap-4">
            <li
              class=""
              v-for="nav in [
                {
                  name: 'Dashboard',
                  path: '/admin',
                  icon: Gauge,
                },
                {
                  name: 'Investor',
                  path: '/admin/investor',
                  icon: Users,
                },
                {
                  name: 'Transaction',
                  path: '/admin/transaction',
                  icon: ReceiptText,
                },
                {
                  name: 'History',
                  path: '/admin/history',
                  icon: ClipboardClock,
                },
                {
                  name: 'Account',
                  path: '/admin/account',
                  icon: CircleUser,
                },
              ]"
              :key="nav.path"
            >
              <router-link
                :to="nav.path"
                class="flex items-center gap-2 p-3 rounded-xl hover:bg-blue-900 font-medium text-sm text-slate-600 hover:text-white transition-all duration-300"
                exact-active-class="bg-blue-900 text-white font-semibold"
              >
                <!-- <i :class="nav.icon"></i> -->
                <component :is="nav.icon" class="w-4 h-4" />
                <span>{{ nav.name }}</span>
              </router-link>
            </li>
            <li
              class="flex items-center cursor-pointer gap-2 p-3 rounded-xl hover:bg-red-700 font-medium text-sm text-white transition-all duration-300 bg-red-600"
            >
              <LogOut class="w-4 h-4" />
              <span>Logout</span>
            </li>
          </ul>
        </nav>
      </aside>
      <div class="flex-1">
        <header
          class="flex justify-between px-8 bg-blue-800 text-white h-20 items-center sticky top-0"
        >
          <h1 class="text-2xl font-semibold">Emdea Investor</h1>
          <div
            class="flex items-center gap-2 px-4 py-2 rounded-3xl border-2 border-white"
          >
            Investor
            <UserRound class="h-6 w-6" />
          </div>
        </header>
        <main class="p-8">
          <RouterView />
        </main>
      </div>
    </div>
  </div>
</template>
