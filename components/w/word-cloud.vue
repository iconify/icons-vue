<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v1qp_8b1f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="9" x2="15" y1="4.5" y2="4.5"/><line x1="5" x2="10" y1="8.5" y2="8.5"/><line x1="12.5" x2="19" y1="8.5" y2="8.5"/><rect class="v1qp_8b1f"/><line x1="17" x2="21" y1="13.25" y2="13.25"/><line x1="6" x2="10.5" y1="18.5" y2="18.5"/><line x1="13" x2="18" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:word-cloud" /></template>
