<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vhf3_kexp.css';
import '../../css/y/yd4qsui5t.css';
import '../../css/r/r92ux-bii.css';
import '../../css/o/o-36rtbpi.css';
import '../../css/n/nr_c3bb1l.css';
import '../../css/p/pvig-xbau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vhf3_kexp"/><path class="yd4qsui5t"/><path class="r92ux-bii"/><path class="o-36rtbpi"/><path class="nr_c3bb1l"/><path class="pvig-xbau"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chart-no-axes-combined" /></template>
