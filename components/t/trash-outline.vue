<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h_l_minsn.css';
import '../../css/b/bb78nkbrb.css';
import '../../css/s/shlnr1b3d.css';
import '../../css/k/kp3fvhbvq.css';
import '../../css/m/mklxx5boy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h_l_minsn"/><path class="bb78nkbrb"/><path class="shlnr1b3d"/><path class="kp3fvhbvq"/><path class="mklxx5boy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:trash-outline" /></template>
