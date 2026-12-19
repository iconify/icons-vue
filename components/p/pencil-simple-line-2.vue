<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qua9aiz2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qua9aiz2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pencil-simple-line-2" /></template>
