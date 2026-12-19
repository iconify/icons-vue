<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/or-6j9bxm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="or-6j9bxm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:line-point-circle" /></template>
