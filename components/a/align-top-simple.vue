<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ondpqfbwt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ondpqfbwt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-top-simple" /></template>
