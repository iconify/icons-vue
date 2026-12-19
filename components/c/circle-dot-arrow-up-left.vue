<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uq4zvcndw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uq4zvcndw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dot-arrow-up-left" /></template>
