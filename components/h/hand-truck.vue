<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a2h6d7bdn.css';
import '../../css/w/w4s1mvbpd.css';
import '../../css/r/rnx9a-xuu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a2h6d7bdn"/><path class="w4s1mvbpd"/><circle class="rnx9a-xuu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hand-truck" /></template>
