<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i959vt7hd.css';
import '../../css/y/ybq1rmb2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i959vt7hd"/><line x1="16.25" x2="10.96" y1="3.11" y2="14.44"/><line x1="18.53" x2="10.37" y1="8.86" y2="5.06"/><path class="ybq1rmb2x"/><line x1="8.25" x2="9.75" y1="17.5" y2="19.75"/><line x1="4.25" x2="5.75" y1="18.75" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kite" /></template>
