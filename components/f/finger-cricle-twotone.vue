<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/z/zqwur5xla.css';
import '../../css/e/erae3eh7p.css';
import '../../css/x/x4e0f3b4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="zqwur5xla"/><path class="erae3eh7p"/><path class="x4e0f3b4m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:finger-cricle-twotone" /></template>
