<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jydxd4bce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jydxd4bce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:italic" /></template>
