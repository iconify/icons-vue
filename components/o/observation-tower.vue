<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zwqfpobkg.css';
import '../../css/s/sskg_hm8f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="2.75" y2="5"/><circle class="zwqfpobkg"/><line x1="8.75" x2="15.25" y1="8.25" y2="8.25"/><path class="sskg_hm8f"/><line x1="6.5" x2="17.5" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:observation-tower" /></template>
