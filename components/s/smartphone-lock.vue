<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/q/q3vy8jb2v.css';
import '../../css/t/t1q71cbog.css';
import '../../css/z/za0327f5m.css';
import '../../css/d/dai8q3bwi.css';
import '../../css/i/i-y4ep1tp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="q3vy8jb2v wm-shadow"/><path class="t1q71cbog wm-shadow"/><path class="za0327f5m"/><path class="dai8q3bwi"/><path class="i-y4ep1tp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:smartphone-lock" /></template>
