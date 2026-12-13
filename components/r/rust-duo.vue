<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tjbfzi-bc.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nnqf65blg.css';
import '../../css/i/ijvubw0vs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary tjbfzi-bc"/><g class="dt0cm9dhy primary"><path class="nnqf65blg"/><path class="ijvubw0vs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:rust-duo" /></template>
