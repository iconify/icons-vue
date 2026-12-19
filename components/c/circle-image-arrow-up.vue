<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d8cc89ywe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d8cc89ywe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-arrow-up" /></template>
