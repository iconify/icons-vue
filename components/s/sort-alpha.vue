<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/d/du2yrbv0o.css';
import '../../css/r/r1ovhlbtf.css';
import '../../css/s/s6hztnhpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="du2yrbv0o wm-k"/><path class="r1ovhlbtf wm-a"/><path class="s6hztnhpp wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:sort-alpha" /></template>
