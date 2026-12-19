<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/b9e54f3pf.css';
import '../../css/y/ybn7njb8u.css';
import '../../css/t/t9kw64bek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="b9e54f3pf"/><path class="ybn7njb8u"/><path class="t9kw64bek"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lock-circle-bold" /></template>
