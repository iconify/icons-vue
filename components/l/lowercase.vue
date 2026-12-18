<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/il3g_hzku.css';
import '../../css/i/iuqufcbvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="il3g_hzku"/><line x1="10.5" x2="10.5" y1="11.5" y2="18.5"/><line x1="14" x2="14" y1="4" y2="18.5"/><circle class="iuqufcbvq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lowercase" /></template>
