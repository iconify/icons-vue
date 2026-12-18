<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lxd_c6fzc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lxd_c6fzc"/><line x1="12" x2="12" y1="3" y2="21"/><line x1="19.794" x2="4.206" y1="7.5" y2="16.5"/><line x1="19.794" x2="4.206" y1="16.5" y2="7.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:isometric" /></template>
