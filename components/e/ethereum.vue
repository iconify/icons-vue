<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xu-jhab7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xu-jhab7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ethereum" /></template>
