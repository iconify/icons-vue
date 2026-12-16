<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2kvgvbvc.css';
import '../../css/b/buvvl5nxa.css';
import '../../css/u/u1q0qnbww.css';
import '../../css/h/h6e9mgb4l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="d2kvgvbvc"><path class="buvvl5nxa"/><path class="u1q0qnbww"/><path class="h6e9mgb4l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:folder-input" /></template>
