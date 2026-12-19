<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a_4b0bbwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a_4b0bbwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-arrow-horiz" /></template>
