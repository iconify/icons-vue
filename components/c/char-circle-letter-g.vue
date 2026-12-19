<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iuqgk31wh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iuqgk31wh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-g" /></template>
