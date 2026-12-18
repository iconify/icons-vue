<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jlpnu3biu.css';
import '../../css/i/i1olzkbgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jlpnu3biu"/><path class="i1olzkbgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:dribbble-duo-stroke" /></template>
