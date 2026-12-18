<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/df7vyobed.css';
import '../../css/i/iylebh-me.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="df7vyobed"/><line x1="9.5" x2="14.5" y1="6.25" y2="6.25"/><rect class="iylebh-me"/><line x1="6.5" x2="17.5" y1="12.5" y2="12.5"/><line x1="6.75" x2="6.75" y1="18.5" y2="21"/><line x1="10.25" x2="10.25" y1="18.5" y2="20"/><line x1="13.75" x2="13.75" y1="18.5" y2="21"/><line x1="17.25" x2="17.25" y1="18.5" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shredder" /></template>
