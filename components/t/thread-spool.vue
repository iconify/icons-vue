<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jg8n9ccbv.css';
import '../../css/g/gw_whdbkg.css';
import '../../css/b/bg89gyb1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jg8n9ccbv"/><rect class="gw_whdbkg"/><path class="bg89gyb1i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:thread-spool" /></template>
