<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1r1euqyt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1r1euqyt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:filter" /></template>
