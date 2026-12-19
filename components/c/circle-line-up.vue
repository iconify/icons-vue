<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/weqx4mbea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="weqx4mbea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-line-up" /></template>
