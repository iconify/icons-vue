<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l99bxyrhi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="l99bxyrhi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:friendica-light" /></template>
