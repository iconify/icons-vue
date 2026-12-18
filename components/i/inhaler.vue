<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1qzstdcu.css';
import '../../css/r/rkrruvb8e.css';
import '../../css/w/wv-rkng5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b1qzstdcu"/><line x1="8" x2="10.75" y1="18.25" y2="18.25"/><circle class="rkrruvb8e"/><circle class="wv-rkng5y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:inhaler" /></template>
