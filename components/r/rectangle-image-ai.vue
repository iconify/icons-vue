<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5288c_dm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5288c_dm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-image-ai" /></template>
