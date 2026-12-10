<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c98iw7bzh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:mail-inbox-24-light" /></template>
<style>
.c98iw7bzh {
  fill: currentColor;
  d: path("M17.75 3A3.25 3.25 0 0 1 21 6.25v11.5A3.25 3.25 0 0 1 17.75 21H6.25A3.25 3.25 0 0 1 3 17.75V6.25A3.25 3.25 0 0 1 6.25 3zM4 17.75A2.25 2.25 0 0 0 6.25 20h11.5A2.25 2.25 0 0 0 20 17.75V14h-4.777c-.218 1.973-1.716 3-3.223 3s-3.005-1.027-3.223-3H4zM6.25 4A2.25 2.25 0 0 0 4 6.25V13h5a.76.76 0 0 1 .735.583l.022.139l.028.28C9.985 15.36 10.996 16 12 16c1.07 0 2.15-.73 2.243-2.278A.764.764 0 0 1 15 13h5V6.25A2.25 2.25 0 0 0 17.75 4z");
}

</style>
