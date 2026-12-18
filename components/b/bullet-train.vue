<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxjfjhfxr.css';
import '../../css/x/xdkpzs_ci.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxjfjhfxr"/><path class="xdkpzs_ci"/><line x1="2.75" x2="9.5" y1="10.5" y2="10.5"/><line x1="2.75" x2="19.75" y1="14" y2="14"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bullet-train" /></template>
