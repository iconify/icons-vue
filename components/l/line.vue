<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fxwnb7vgp.css';
import '../../css/b/bopi9b9jn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="17.5" y1="17.5" y2="6.5"/><circle class="fxwnb7vgp"/><circle class="bopi9b9jn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:line" /></template>
