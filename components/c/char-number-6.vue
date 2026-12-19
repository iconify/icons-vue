<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g6y96z1lc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6y96z1lc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-6" /></template>
