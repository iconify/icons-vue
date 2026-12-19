<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ue2rqgnyo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ue2rqgnyo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-close-quote-round" /></template>
