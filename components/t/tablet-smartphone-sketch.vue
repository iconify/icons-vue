<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/mhfaxbb-g.css';
import '../../css/n/n8r37ac_j.css';
import '../../css/t/tbzhb4bzz.css';
import '../../css/a/a4odmy94o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="mhfaxbb-g"/><path class="n8r37ac_j wm-k"/><path class="tbzhb4bzz wm-k"/><path class="a4odmy94o wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tablet-smartphone-sketch" /></template>
