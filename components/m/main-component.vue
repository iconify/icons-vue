<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f48r6gqvq.css';
import '../../css/i/i48k44b9w.css';
import '../../css/b/budq01b4p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f48r6gqvq"/><path class="i48k44b9w"/><path class="budq01b4p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:main-component" /></template>
