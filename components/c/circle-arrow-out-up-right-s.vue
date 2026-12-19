<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dd3td3b3g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dd3td3b3g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-arrow-out-up-right-s" /></template>
