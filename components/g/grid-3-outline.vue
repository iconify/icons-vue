<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/h/h0dlb6dua.css';
import '../../css/e/eox4stbrp.css';
import '../../css/t/tcjhle-hi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="h0dlb6dua"/><path class="eox4stbrp"/><path class="tcjhle-hi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:grid-3-outline" /></template>
