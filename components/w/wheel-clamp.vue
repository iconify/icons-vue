<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g4hwrbc9t.css';
import '../../css/p/pwxdfk5_k.css';
import '../../css/w/w65cf1buf.css';
import '../../css/h/hzts-rb0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g4hwrbc9t"/><circle class="pwxdfk5_k"/><rect class="w65cf1buf"/><line x1="10.75" x2="14.25" y1="12" y2="12"/><circle class="hzts-rb0q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wheel-clamp" /></template>
