<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fiqa8vbso.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fiqa8vbso"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-sigma" /></template>
