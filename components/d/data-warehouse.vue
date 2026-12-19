<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ucbs5hb6j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ucbs5hb6j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:data-warehouse" /></template>
