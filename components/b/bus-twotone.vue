<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a_4--m-4l.css';
import '../../css/p/p5cve2bgh.css';
import '../../css/g/gmuj7kbxy.css';
import '../../css/d/d6ej3oi3t.css';
import '../../css/y/ymhyxqq5n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a_4--m-4l"/><path class="p5cve2bgh"/><path class="gmuj7kbxy"/><path class="d6ej3oi3t"/><path class="ymhyxqq5n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bus-twotone" /></template>
