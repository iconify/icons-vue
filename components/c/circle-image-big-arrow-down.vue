<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/frsvpq-5u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="frsvpq-5u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-big-arrow-down" /></template>
