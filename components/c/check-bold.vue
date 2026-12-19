<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ag-1enbvw.css';
import '../../css/e/e8b2f9bpb.css';
import '../../css/d/dacwj8tvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ag-1enbvw"/><path class="e8b2f9bpb"/><path class="dacwj8tvb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:check-bold" /></template>
