<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fj7u05b1k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fj7u05b1k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-at" /></template>
