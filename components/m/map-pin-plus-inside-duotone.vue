<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/p1w4uvj5m.css';
import '../../css/n/nb_catcjy.css';
import '../../css/j/jtt8g10_o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="p1w4uvj5m"/><path class="p1w4uvj5m"/><path class="nb_catcjy"/><path class="jtt8g10_o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:map-pin-plus-inside-duotone" /></template>
