<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sf-b46b6e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sf-b46b6e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shopping-bag-ai" /></template>
