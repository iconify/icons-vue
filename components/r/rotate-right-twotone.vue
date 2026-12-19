<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5igz3bor.css';
import '../../css/z/zuc71qykr.css';
import '../../css/i/i6xm63b5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b5igz3bor"/><path class="zuc71qykr"/><path class="i6xm63b5j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:rotate-right-twotone" /></template>
