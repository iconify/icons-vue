<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d5y-5-brx.css';
import '../../css/i/ihitc5bnd.css';
import '../../css/w/wew0vnk_n.css';
import '../../css/g/gm7kazb-p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d5y-5-brx"/><path class="ihitc5bnd"/><path class="wew0vnk_n"/><path class="gm7kazb-p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:arrow-down-duotone" /></template>
