<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xazm0bcfe.css';
import '../../css/y/yitct_buo.css';
import '../../css/a/at_r8hs9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xazm0bcfe"/><circle class="yitct_buo"/><path class="at_r8hs9a"/><line x1="16" x2="16" y1="8.5" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:kill-switch" /></template>
