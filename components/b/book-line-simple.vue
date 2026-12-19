<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q7mfl7sho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q7mfl7sho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-line-simple" /></template>
