<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/d2wj_xbtz.css';
import '../../css/d/dblwtij6k.css';
import '../../css/s/ss0r43b7t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d2wj_xbtz"/><path class="dblwtij6k"/><path class="ss0r43b7t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:camera" /></template>
