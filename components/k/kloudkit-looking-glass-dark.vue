<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/immxtobty.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="immxtobty"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kloudkit-looking-glass-dark" /></template>
