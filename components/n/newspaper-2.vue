<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g6oghzbrj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6oghzbrj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:newspaper-2" /></template>
