<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0aicgbdr.css';
import '../../css/f/f77y7if9l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0aicgbdr"/><path class="f77y7if9l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:upload-up-duo-stroke" /></template>
