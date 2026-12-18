<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/ldch_rb3e.css';
import '../../css/n/ngshhsxmq.css';
import '../../css/m/m_wo7rbeo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ldch_rb3e"/><circle class="ngshhsxmq"/><line x1="4" x2="20" y1="5.5" y2="5.5"/><path class="m_wo7rbeo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:money-transfer" /></template>
