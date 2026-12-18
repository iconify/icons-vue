<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfuyqj3rc.css';
import '../../css/g/gd3tkudvm.css';
import '../../css/a/av35a1buh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sfuyqj3rc"/><line x1="6.5" x2="9.5" y1="8.5" y2="8.5"/><path class="gd3tkudvm"/><path class="av35a1buh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kpi" /></template>
