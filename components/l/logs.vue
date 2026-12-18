<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xftrecc6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xftrecc6u"/><line x1="6.75" x2="7.5" y1="8.5" y2="8.5"/><line x1="10.5" x2="17.5" y1="8.5" y2="8.5"/><line x1="6.75" x2="7.5" y1="12" y2="12"/><line x1="10.5" x2="15.5" y1="12" y2="12"/><line x1="6.75" x2="7.5" y1="15.5" y2="15.5"/><line x1="10.5" x2="16.5" y1="15.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:logs" /></template>
