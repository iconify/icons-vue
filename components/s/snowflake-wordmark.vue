<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xwop75d2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="xwop75d2k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:snowflake-wordmark" /></template>
