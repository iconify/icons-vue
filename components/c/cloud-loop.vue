<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gqyuoo4ks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gqyuoo4ks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-loop" /></template>
