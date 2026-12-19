<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bm50d4suk.css';
import '../../css/p/p0wnzob7s.css';
import '../../css/x/xcoxr1bib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bm50d4suk"/><path class="p0wnzob7s"/><path class="xcoxr1bib"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:align-top-twotone" /></template>
