<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h9lut2byu.css';
import '../../css/s/smyij3pov.css';
import '../../css/o/onqhcnh3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h9lut2byu"/><path class="smyij3pov"/><path class="onqhcnh3x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cannabis-filled" /></template>
