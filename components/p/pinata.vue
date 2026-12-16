<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/i/ind8sfb8r.css';
import '../../css/n/n8zbrqsir.css';
import '../../css/d/dxbpe0bgw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="ind8sfb8r"/><path class="n8zbrqsir"/><path class="dxbpe0bgw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:pinata" /></template>
