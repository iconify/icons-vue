<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ifmfo8sqo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ifmfo8sqo"/><line x1="6.75" x2="6.75" y1="9.5" y2="11.5"/><line x1="10.25" x2="10.25" y1="7" y2="14"/><line x1="13.75" x2="13.75" y1="8.5" y2="12.5"/><line x1="17.25" x2="17.25" y1="9.5" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chat-voice" /></template>
