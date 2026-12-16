<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sd24jtb6b.css';
import '../../css/m/mti16y02z.css';
import '../../css/w/w63kddbyp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sd24jtb6b"/><path class="mti16y02z wm-a"/><path class="w63kddbyp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avocado-duo" /></template>
