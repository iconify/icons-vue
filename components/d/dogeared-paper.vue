<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iyv9j4psg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="iyv9j4psg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dogeared-paper" /></template>
