<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xf23byb-r.css';
import '../../css/d/dsgbmqbbg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xf23byb-r"/><path class="dsgbmqbbg"/><line x1="10.5" x2="10.5" y1="5.75" y2="6.25"/><line x1="13.5" x2="13.5" y1="5.75" y2="6.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:usb" /></template>
