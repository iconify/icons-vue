<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rj106cbwy.css';
import '../../css/a/a-itx2g8j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="rj106cbwy"/><path class="a-itx2g8j"/><line x1="12" x2="12" y1="13.75" y2="20.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:person-reading" /></template>
