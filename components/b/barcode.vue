<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nxab-kxlu.css';
import '../../css/e/el0n_ccnv.css';
import '../../css/w/wew0vnk_n.css';
import '../../css/g/gtsw5xviq.css';
import '../../css/x/xao2ebc6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nxab-kxlu"/><path class="el0n_ccnv"/><path class="wew0vnk_n"/><path class="gtsw5xviq"/><path class="xao2ebc6f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:barcode" /></template>
