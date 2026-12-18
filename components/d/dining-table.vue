<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kbmmnbgvu.css';
import '../../css/s/sijkd9bbp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kbmmnbgvu"/><line x1="5.5" x2="5.5" y1="13.5" y2="20.5"/><line x1="18.5" x2="18.5" y1="13.5" y2="20.5"/><path class="sijkd9bbp"/><line x1="9" x2="9" y1="13.5" y2="18.5"/><line x1="15" x2="15" y1="13.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dining-table" /></template>
