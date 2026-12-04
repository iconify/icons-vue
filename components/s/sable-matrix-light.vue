<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zlyb5wb4l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="zlyb5wb4l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:sable-matrix-light" /></template>
