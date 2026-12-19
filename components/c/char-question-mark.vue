<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hdpen_b7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hdpen_b7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-question-mark" /></template>
