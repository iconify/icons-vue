<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fvkl8wrkp.css';
import '../../css/j/jo4zo_b6h.css';
import '../../css/t/tpbj3bcgj.css';
import '../../css/h/h4-fy_bad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fvkl8wrkp wm-k"/><path class="jo4zo_b6h wm-a"/><path class="tpbj3bcgj wm-s"/><path class="h4-fy_bad wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:kite" /></template>
