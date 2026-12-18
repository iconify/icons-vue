<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qmtvlrbow.css';
import '../../css/b/b7sorh22d.css';
import '../../css/h/hg1i4gbic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qmtvlrbow"/><path class="b7sorh22d"/><line x1="9" x2="9" y1="17.5" y2="21"/><path class="hg1i4gbic"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ai-voice" /></template>
