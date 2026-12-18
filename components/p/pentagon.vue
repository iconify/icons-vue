<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwpt2sdvp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fwpt2sdvp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:pentagon" /></template>
