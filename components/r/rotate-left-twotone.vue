<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s_dfghn5w.css';
import '../../css/z/z14i86b7b.css';
import '../../css/l/l6unsxbdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s_dfghn5w"/><path class="z14i86b7b"/><path class="l6unsxbdf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:rotate-left-twotone" /></template>
