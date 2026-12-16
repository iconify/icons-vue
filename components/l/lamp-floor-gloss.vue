<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kxjyci0gy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kxjyci0gy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lamp-floor-gloss" /></template>
