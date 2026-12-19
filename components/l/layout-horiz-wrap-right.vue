<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v1n1o8beg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v1n1o8beg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-horiz-wrap-right" /></template>
