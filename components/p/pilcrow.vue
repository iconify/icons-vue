<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mr-vn2wud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mr-vn2wud"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:pilcrow" /></template>
