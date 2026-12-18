<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e5e8xu3yp.css';
import '../../css/k/k78ywd-qs.css';
import '../../css/s/s9d8c4bsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="3" y1="5.5" y2="19.5"/><path class="e5e8xu3yp"/><circle class="k78ywd-qs"/><path class="s9d8c4bsj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bed-plus" /></template>
