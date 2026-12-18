<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uv9xfpd7k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uv9xfpd7k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-left" /></template>
