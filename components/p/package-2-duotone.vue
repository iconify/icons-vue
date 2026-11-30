<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f3pjwobct.css';
import '../../css/f/fnf6pdbdu.css';
import '../../css/c/czhtmcz8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f3pjwobct"/><path class="fnf6pdbdu"/><path class="f3pjwobct"/><path class="czhtmcz8k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:package-2-duotone" /></template>
