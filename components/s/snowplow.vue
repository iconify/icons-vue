<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a909i3bnt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":332,"height":300};
const content = `<path class="a909i3bnt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:snowplow" /></template>
