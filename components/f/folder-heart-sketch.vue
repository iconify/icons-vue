<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/v/vs4kybcho.css';
import '../../css/q/qbncdtbra.css';
import '../../css/v/v0mct0bdy.css';
import '../../css/q/qiulozb1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="vs4kybcho"/><path class="qbncdtbra wm-a"/><path class="v0mct0bdy wm-k"/><path class="qiulozb1q wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-heart-sketch" /></template>
