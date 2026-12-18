<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/ar7y4mr-t.css';
import '../../css/x/xcgdk77gf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="19.5" y1="8" y2="8"/><path class="ar7y4mr-t"/><line x1="20" x2="4.5" y1="16" y2="16"/><path class="xcgdk77gf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:exchange" /></template>
