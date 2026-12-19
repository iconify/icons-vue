<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jr3amc6qe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jr3amc6qe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-shield" /></template>
