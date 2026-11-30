<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/q/q_if-1t2b.css';
import '../../css/x/xu_r_gb1i.css';
import '../../css/n/nbqssjb9c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="q_if-1t2b"/><path class="xu_r_gb1i"/><path class="nbqssjb9c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:steering-wheel-duotone" /></template>
