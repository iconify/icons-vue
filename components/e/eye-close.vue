<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zpy6j-b9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zpy6j-b9z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:eye-close" /></template>
