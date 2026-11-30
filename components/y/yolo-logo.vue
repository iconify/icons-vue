<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-lr-sbln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-lr-sbln"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:yolo-logo" /></template>
