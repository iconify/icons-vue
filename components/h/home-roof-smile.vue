<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e7no5l8rr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e7no5l8rr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-roof-smile" /></template>
