<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g0qbt0ywl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g0qbt0ywl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-cloud" /></template>
