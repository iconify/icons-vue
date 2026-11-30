<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/piuju_m8o.css';
import '../../css/d/danfipb2t.css';
import '../../css/s/s6_doov1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="piuju_m8o"/><path class="danfipb2t"/><path class="s6_doov1j"/><path class="piuju_m8o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:timer-duotone" /></template>
