<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fbpbt0ile.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fbpbt0ile"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-blocks-horiz-bottom" /></template>
