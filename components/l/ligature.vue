<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dlmn5hb_m.css';
import '../../css/d/d1l9zybnu.css';
import '../../css/l/lymn1951z.css';
import '../../css/s/s7bcm8ban.css';
import '../../css/k/kpqx3kqbl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dlmn5hb_m"/><path class="d1l9zybnu"/><path class="lymn1951z"/><path class="s7bcm8ban"/><path class="kpqx3kqbl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ligature" /></template>
