<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/ghpnb5bbk.css';
import '../../css/w/wzttx6b3i.css';
import '../../css/q/ql3ovbcxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ghpnb5bbk"/><circle class="wzttx6b3i"/><line x1="17.07" x2="6.93" y1="13.74" y2="6.51"/><circle class="ql3ovbcxp"/><line x1="6.5" x2="6.5" y1="16.5" y2="18"/><line x1="9.5" x2="9.5" y1="16.5" y2="18"/><line x1="12.5" x2="12.5" y1="16.5" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:paper-cutter" /></template>
