<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5ed8oixm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="f5ed8oixm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:redis-dark" /></template>
