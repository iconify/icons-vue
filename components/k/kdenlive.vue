<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g_y2k6dix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="g_y2k6dix"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:kdenlive" /></template>
