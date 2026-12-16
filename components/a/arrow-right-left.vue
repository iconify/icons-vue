<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/l/l3fe_2bvk.css';
import '../../css/x/xgj2oabur.css';
import '../../css/n/n8-fr8bra.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="l3fe_2bvk wm-k"/><path class="wm-a xgj2oabur"/><path class="n8-fr8bra wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:arrow-right-left" /></template>
