<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zsdxkl04o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zsdxkl04o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:heart-sparkles" /></template>
