<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xj584jg1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xj584jg1r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-2-plus" /></template>
