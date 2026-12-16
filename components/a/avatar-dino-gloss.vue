<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hps4ybcda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hps4ybcda wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avatar-dino-gloss" /></template>
