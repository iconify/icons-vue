<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c7og65pwq.css';
import '../../css/g/g8yzohslb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c7og65pwq"/><line x1="9.52" x2="10.36" y1="11" y2="14.14"/><line x1="12.64" x2="13.74" y1="9.13" y2="13.24"/><line x1="16.54" x2="17.12" y1="10.16" y2="12.33"/><path class="g8yzohslb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hand-wave" /></template>
