<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kk83wvqkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kk83wvqkz"/><line x1="9" x2="14.5" y1="12" y2="6.5"/><line x1="9.5" x2="15" y1="17" y2="11.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:screen-protector" /></template>
