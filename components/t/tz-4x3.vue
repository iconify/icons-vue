<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f1iprnb1m.css';
import '../../css/n/nv9qcacyl.css';
import '../../css/s/s2tk5eb2l.css';
import '../../css/p/p2eermexk.css';
import '../../css/f/f-5688buf.css';
import '../../css/s/s2qs7elbu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<defs><clipPath id="SVGZoARhb6Q"><path class="f1iprnb1m"/></clipPath></defs><g clip-path="url(#SVGZoARhb6Q)" transform="matrix(4 0 0 4 -40 0)" class="nv9qcacyl"><path class="s2tk5eb2l"/><path class="p2eermexk"/><path class="f-5688buf"/><path class="s2qs7elbu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:tz-4x3" /></template>
