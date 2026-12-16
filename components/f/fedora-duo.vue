<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a950dcc7p.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bta7z7b6i.css';
import '../../css/s/sr3a9wtqy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a950dcc7p secondary"/><g class="dt0cm9dhy primary"><path class="bta7z7b6i"/><path class="sr3a9wtqy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:fedora-duo" /></template>
