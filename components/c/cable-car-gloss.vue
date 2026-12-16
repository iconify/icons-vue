<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y_9hn1h9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k y_9hn1h9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cable-car-gloss" /></template>
