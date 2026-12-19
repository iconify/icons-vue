<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/am7rrocob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="am7rrocob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-minus-bold" /></template>
