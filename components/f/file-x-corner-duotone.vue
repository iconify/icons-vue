<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/az6smgbdd.css';
import '../../css/c/cpufpoz9c.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/y/yxy7ourvc.css';
import '../../css/m/mg83j5sxk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="az6smgbdd"/><path class="cpufpoz9c"/><path class="boz1ay-3b"/><path class="yxy7ourvc"/><path class="mg83j5sxk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:file-x-corner-duotone" /></template>
