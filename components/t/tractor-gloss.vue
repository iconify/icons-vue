<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ofcf3x9zo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ofcf3x9zo wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tractor-gloss" /></template>
