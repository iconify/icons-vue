<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/x/xol3axbhr.css';
import '../../css/u/ug3z9lush.css';
import '../../css/r/r9g7owbnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="xol3axbhr"/><path class="ug3z9lush"/><path class="r9g7owbnq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:log-in-duotone" /></template>
