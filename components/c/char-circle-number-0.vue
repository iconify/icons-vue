<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ko58q35yx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ko58q35yx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-0" /></template>
