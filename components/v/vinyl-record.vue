<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxf7ol1-y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="nxf7ol1-y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:vinyl-record" /></template>
