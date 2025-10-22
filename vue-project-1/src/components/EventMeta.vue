<script setup lang="ts">
import type { Event } from '@/types'

defineProps<{
  event: Event
}>()
</script>

<template>
  <div class="event-meta">
    <p>{{ event.category }}</p>
    <p>{{ event.organizer }}</p>
  </div>
</template>

<style scoped>
.event-meta {
  font-size: 14px;
  text-align: right;
  margin-top: 10px;
}

.event-meta p {
  margin: 2px 0;
  font-size: 14px;
}
</style>
