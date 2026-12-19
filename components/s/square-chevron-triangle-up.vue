<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vq6fm8bvx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vq6fm8bvx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-triangle-up" /></template>
