<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yatihn92n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="yatihn92n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:pentagram" /></template>
