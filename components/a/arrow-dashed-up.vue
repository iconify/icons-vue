<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f3lpqaclw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="20.5" y2="19.5"/><line x1="12" x2="12" y1="15" y2="13.5"/><line x1="12" x2="12" y1="9" y2="4"/><path class="f3lpqaclw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-dashed-up" /></template>
