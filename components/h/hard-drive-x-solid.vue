<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ki_2b6dfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ki_2b6dfj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:hard-drive-x-solid" /></template>
