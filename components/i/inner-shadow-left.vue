<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5n-_qbqt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i5n-_qbqt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inner-shadow-left" /></template>
