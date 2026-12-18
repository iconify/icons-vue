<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jbyletblp.css';
import '../../css/b/bcrla3iho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jbyletblp"/><path class="bcrla3iho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy-copied-duo-stroke" /></template>
