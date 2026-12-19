<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k7pqceb8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k7pqceb8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-trending-up" /></template>
