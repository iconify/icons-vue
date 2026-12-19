<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yqi9-tbut.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yqi9-tbut"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layer-blur-half-effect" /></template>
