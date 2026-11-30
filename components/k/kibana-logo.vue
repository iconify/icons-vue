<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cv36zccst.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cv36zccst"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kibana-logo" /></template>
