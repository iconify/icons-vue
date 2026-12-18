<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zpalj2blb.css';
import '../../css/p/pg6gwubkh.css';
import '../../css/s/s5viyubzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zpalj2blb"/><rect class="pg6gwubkh"/><path class="s5viyubzo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cable-tie" /></template>
