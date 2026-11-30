<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pr6b_wyxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pr6b_wyxe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:line-squiggle" /></template>
