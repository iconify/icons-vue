<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vtwrtdbsf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vtwrtdbsf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:quatrefoil-straight-cross-horiz" /></template>
