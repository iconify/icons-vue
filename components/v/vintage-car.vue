<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/alnl31b_k.css';
import '../../css/i/irh1k2bwn.css';
import '../../css/h/hfs--cnxd.css';
import '../../css/u/uev_wgf2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="alnl31b_k"/><path class="irh1k2bwn"/><line x1="10.5" x2="13.5" y1="16" y2="16"/><circle class="hfs--cnxd"/><circle class="uev_wgf2k"/><line x1="4" x2="12" y1="8.5" y2="8.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vintage-car" /></template>
