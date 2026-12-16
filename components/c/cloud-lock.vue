<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xv2ubnbql.css';
import '../../css/g/gnddulbum.css';
import '../../css/y/yz8id7znw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xv2ubnbql"/><path class="gnddulbum wm-a"/><path class="wm-s yz8id7znw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cloud-lock" /></template>
