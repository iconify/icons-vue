<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/p/phmn2lefk.css';
import '../../css/p/p8yodsbht.css';
import '../../css/u/uv6qcy5qc.css';
import '../../css/o/ok862hsap.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="phmn2lefk"/><path class="p8yodsbht"/><path class="uv6qcy5qc"/><path class="ok862hsap"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:message-square" /></template>
