<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/um8jk1b6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="um8jk1b6k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-multiply" /></template>
