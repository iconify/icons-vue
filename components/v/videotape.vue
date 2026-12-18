<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_b-v7bhy.css';
import '../../css/l/l7xcg_b_b.css';
import '../../css/b/bg-itefkk.css';
import '../../css/w/wbxegabyb.css';
import '../../css/x/xno224b9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h_b-v7bhy"/><path class="l7xcg_b_b"/><line x1="17.75" x2="21.25" y1="10" y2="6.5"/><rect class="bg-itefkk"/><circle class="wbxegabyb"/><circle class="xno224b9a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:videotape" /></template>
