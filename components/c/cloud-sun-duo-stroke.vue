<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zc2auqb8k.css';
import '../../css/u/u-sh2v68h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zc2auqb8k"/><path class="u-sh2v68h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cloud-sun-duo-stroke" /></template>
