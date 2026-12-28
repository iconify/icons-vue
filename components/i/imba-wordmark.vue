<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a0xp51lqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="a0xp51lqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:imba-wordmark" /></template>
