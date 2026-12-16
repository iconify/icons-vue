<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/ffrfe0bwv.css';
import '../../css/w/w65hh1wdu.css';
import '../../css/b/bjd69pzgo.css';
import '../../css/o/o0i2yebwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><ellipse class="ffrfe0bwv wm-k"/><path class="w65hh1wdu wm-k"/><path class="bjd69pzgo wm-s"/><path class="o0i2yebwo wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lunar-drum" /></template>
