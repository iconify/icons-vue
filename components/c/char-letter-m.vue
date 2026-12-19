<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t_c23zbfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t_c23zbfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-letter-m" /></template>
