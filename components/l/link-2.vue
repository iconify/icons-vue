<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cy2g59b2y.css';
import '../../css/l/lkeio49yv.css';
import '../../css/h/h8w7s986h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cy2g59b2y"/><path class="lkeio49yv"/><path class="h8w7s986h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:link-2" /></template>
