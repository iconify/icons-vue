<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/no005mbng.css';
import '../../css/i/ipad7w7cn.css';
import '../../css/f/fodolabwq.css';
import '../../css/d/ds2fgwbpc.css';
import '../../css/x/xes1cybzc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="no005mbng"/><circle class="ipad7w7cn"/><circle class="fodolabwq"/><path class="ds2fgwbpc"/><circle class="xes1cybzc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:olive" /></template>
