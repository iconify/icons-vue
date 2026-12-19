<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b8d8fq3fz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b8d8fq3fz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chair" /></template>
