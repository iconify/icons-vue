<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/drosx-f4c.css';
import '../../css/t/tana2bs1y.css';
import '../../css/m/mzaatvbfv.css';
import '../../css/h/hsaq_kbtv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="drosx-f4c"/><path class="tana2bs1y"/><path class="mzaatvbfv"/><path class="hsaq_kbtv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:handle-bottom-right-duotone" /></template>
