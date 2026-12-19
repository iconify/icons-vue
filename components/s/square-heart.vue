<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p1r7vopik.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p1r7vopik"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-heart" /></template>
