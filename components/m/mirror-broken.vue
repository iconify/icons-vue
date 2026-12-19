<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cq65yf49t.css';
import '../../css/a/aly9r3b7w.css';
import '../../css/s/sgv47cccj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cq65yf49t"/><path class="aly9r3b7w"/><path class="sgv47cccj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mirror-broken" /></template>
