<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vpg_t9oam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="20.5" y1="6" y2="6"/><line x1="3.5" x2="6" y1="12" y2="12"/><line x1="18" x2="20.5" y1="12" y2="12"/><line x1="9" x2="15" y1="12" y2="12"/><path class="vpg_t9oam"/><line x1="3.5" x2="20.5" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:word-spacing" /></template>
