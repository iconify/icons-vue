<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qbm9ivblo.css';
import '../../css/k/klkzuyb8n.css';
import '../../css/a/ahudp3b3a.css';
import '../../css/n/niybcgcgj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qbm9ivblo"/><path class="klkzuyb8n"/><circle class="ahudp3b3a"/><path class="niybcgcgj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:address-book" /></template>
