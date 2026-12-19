<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gwve1vbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gwve1vbqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-check" /></template>
