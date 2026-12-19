<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bh5wc66gn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bh5wc66gn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-circle-down-bold" /></template>
