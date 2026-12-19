<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ehl5thank.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ehl5thank"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-q" /></template>
