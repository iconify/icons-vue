<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/si4l162ci.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="si4l162ci"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:coughing-face-with-spittle-in-circle-outline" /></template>
