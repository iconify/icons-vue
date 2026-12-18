<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qcxdkubrs.css';
import '../../css/g/gc0zct6yo.css';
import '../../css/h/hvlold65q.css';
import '../../css/h/hgmq58j-w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="qcxdkubrs"/><rect class="gc0zct6yo"/><rect class="hvlold65q"/><line x1="9.5" x2="14.5" y1="6.25" y2="6.25"/><line x1="6.25" x2="6.25" y1="9.5" y2="14.5"/><path class="hgmq58j-w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:workflow-check" /></template>
