<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bjf325b_f.css';
import '../../css/a/asdz-u81i.css';
import '../../css/l/l85p7cc9k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="bjf325b_f"/><rect class="asdz-u81i"/><circle class="l85p7cc9k"/><line x1="6" x2="6" y1="17" y2="19.5"/><line x1="18" x2="18" y1="17" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:set-top-box" /></template>
