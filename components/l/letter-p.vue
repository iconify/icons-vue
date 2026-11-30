<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m4p1mdx4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m4p1mdx4a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-p" /></template>
