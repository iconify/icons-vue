<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l2qto2utp.css';
import '../../css/i/iq7c02bsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="l2qto2utp"/><line x1="3" x2="21" y1="14.5" y2="14.5"/><line x1="12" x2="12" y1="14.5" y2="19.5"/><circle class="iq7c02bsp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trackpad" /></template>
