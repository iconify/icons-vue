<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g1nbhe1lh.css';
import '../../css/l/lgxiwgmzy.css';
import '../../css/b/bwfyn9d1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="g1nbhe1lh"/><path class="lgxiwgmzy"/><circle class="bwfyn9d1q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:money-clip" /></template>
