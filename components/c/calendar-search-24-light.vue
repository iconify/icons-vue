<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v6kkdgj2i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:calendar-search-24-light" /></template>
<style>
.v6kkdgj2i {
  fill: currentColor;
  d: path("M5.5 12a4.5 4.5 0 0 1 3.515 7.308l2.839 2.839a.5.5 0 1 1-.707.707l-2.84-2.84A4.5 4.5 0 1 1 5.5 12m0 1a3.5 3.5 0 1 0 0 7a3.5 3.5 0 0 0 0-7M17.75 3A3.25 3.25 0 0 1 21 6.25v11.5A3.25 3.25 0 0 1 17.75 21h-5.629l-1-1h6.629A2.25 2.25 0 0 0 20 17.75V8H4v3.208q-.524.149-1 .393V6.25A3.25 3.25 0 0 1 6.25 3zM6.25 4A2.25 2.25 0 0 0 4 6.25V7h16v-.75A2.25 2.25 0 0 0 17.75 4z");
}

</style>
