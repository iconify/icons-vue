<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hun7fm_1n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="hun7fm_1n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:woozy-face-in-circle-outline" /></template>
