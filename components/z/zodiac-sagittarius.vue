<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qtj-xccdg.css';
import '../../css/r/ri23fjhzm.css';
import '../../css/a/arq593bkp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qtj-xccdg"/><path class="ri23fjhzm"/><path class="arq593bkp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zodiac-sagittarius" /></template>
