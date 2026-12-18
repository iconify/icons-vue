<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/al8mucqsy.css';
import '../../css/s/shtiujbfz.css';
import '../../css/d/dfn05u9az.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="al8mucqsy"/><path class="shtiujbfz"/><rect class="dfn05u9az"/><line x1="7" x2="17" y1="6.5" y2="6.5"/><line x1="14.5" x2="17.5" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chat-thread" /></template>
