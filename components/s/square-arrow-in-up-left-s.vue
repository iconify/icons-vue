<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b2yscpb1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b2yscpb1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-in-up-left-s" /></template>
