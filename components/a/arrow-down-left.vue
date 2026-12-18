<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c3gls5bxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c3gls5bxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-down-left" /></template>
