<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v8xli5b-s.css';
import '../../css/z/zl3pfjbxr.css';
import '../../css/a/a6lkoxiuk.css';
import '../../css/f/fmk9fwvwr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="v8xli5b-s"/><path class="zl3pfjbxr"/><path class="a6lkoxiuk"/><path class="fmk9fwvwr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:broccoli" /></template>
