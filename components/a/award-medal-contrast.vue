<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ov4rsvgfq.css';
import '../../css/d/denwo6bnr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ov4rsvgfq"/><path class="denwo6bnr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:award-medal-contrast" /></template>
