<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gqg-c0bag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gqg-c0bag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-corner-chevron-up" /></template>
