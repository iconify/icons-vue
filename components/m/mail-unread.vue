<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qnak72g-c.css';
import '../../css/f/furd58bwb.css';
import '../../css/y/ybufkabpo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qnak72g-c"/><path class="furd58bwb"/><circle class="ybufkabpo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mail-unread" /></template>
