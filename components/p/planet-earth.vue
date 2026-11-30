<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqnmq9bbw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqnmq9bbw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:planet-earth" /></template>
