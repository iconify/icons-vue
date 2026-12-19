<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fveqk8jlu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fveqk8jlu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server" /></template>
