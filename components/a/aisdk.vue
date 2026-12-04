<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cecog3b-l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cecog3b-l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:aisdk" /></template>
