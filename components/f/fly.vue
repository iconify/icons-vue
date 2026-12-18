<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/n3vplac1k.css';
import '../../css/l/ldwz_fb8w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="n3vplac1k"/><path class="ldwz_fb8w"/><line x1="9.5" x2="14.5" y1="14.75" y2="14.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fly" /></template>
