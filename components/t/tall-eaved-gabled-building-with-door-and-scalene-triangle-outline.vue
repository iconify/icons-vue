<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xd1n2u3yu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="xd1n2u3yu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:tall-eaved-gabled-building-with-door-and-scalene-triangle-outline" /></template>
