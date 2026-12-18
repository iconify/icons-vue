<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wiq2o5b9k.css';
import '../../css/y/y_suuz0xi.css';
import '../../css/q/qtzf8tb7q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wiq2o5b9k"/><line x1="3" x2="21" y1="10" y2="10"/><line x1="8" x2="8" y1="3" y2="7"/><line x1="16" x2="16" y1="3" y2="7"/><circle class="y_suuz0xi"/><path class="qtzf8tb7q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:calendar-users" /></template>
