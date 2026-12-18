<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/y4f96p8po.css';
import '../../css/m/m_8s6ib6w.css';
import '../../css/s/sd90bmboi.css';
import '../../css/g/guf39qhld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="y4f96p8po"/><line x1="6.5" x2="6.5" y1="13.5" y2="15.5"/><line x1="10.5" x2="10.5" y1="13.5" y2="15.5"/><path class="m_8s6ib6w"/><circle class="sd90bmboi"/><circle class="guf39qhld"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:multi-agent" /></template>
