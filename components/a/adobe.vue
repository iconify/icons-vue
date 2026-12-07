<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k09cusb2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k09cusb2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="reicon:adobe" /></template>
