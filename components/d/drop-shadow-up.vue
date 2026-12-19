<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r8q8yab7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r8q8yab7c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:drop-shadow-up" /></template>
