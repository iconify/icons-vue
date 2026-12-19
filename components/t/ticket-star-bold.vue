<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hvnpc6_0y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hvnpc6_0y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-star-bold" /></template>
