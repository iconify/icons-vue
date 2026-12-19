<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wwi4oh1mf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wwi4oh1mf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-double-up" /></template>
