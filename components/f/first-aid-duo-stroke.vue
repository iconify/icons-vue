<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wen8s17rv.css';
import '../../css/c/c8hqwzbal.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wen8s17rv"/><path class="c8hqwzbal"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:first-aid-duo-stroke" /></template>
